# Storage and encryption

## The rule, first

One argument decides how a value is protected:

```ts
await ctx.store.put('token', value); // 'server' (default)
await ctx.store.put('secret', value, { encryption: 'session' });
await ctx.store.put('color', value, { encryption: 'none' });
```

- **`'server'`, the default**: encrypted at rest, the server can always read
  it back. Right for API keys, tokens, cached data, anything a background job
  needs. Works in handlers AND in services. When in doubt, use this.
- **`'session'`**: for user secrets the server operator must not be able to
  read when the workspace owner enables password encryption. Handlers only:
  reads can throw `locked` (session sealed) or `forbidden` (foreign caller),
  and your UI must tolerate both. Client-side, `deveye-sdk-client` gives you
  the pieces: wrap the call in `withSecrecy(...)` to retry once after the
  global unlock prompt, or read `useSecrecy()` and keep the screen usable
  while showing locked rows as such. **Never available in background
  services**: if your scheduler needs the value, store a `'server'` projection
  instead.
- **`'none'`**: plaintext, for non-sensitive metadata you want to query in SQL.

The mode is stored per row, so a read always knows how to decrypt. The wrong
thing is made hard on purpose: the sessionless store's type does not accept
`'session'`, and reading a session row from a service throws loudly instead of
returning garbage.

Both of these are ciphers the **server** holds: while a session is unlocked,
it reads `'session'` data to hand it to you. What the server must never read
at all goes to the [browser tier](#the-browser-tier-what-the-server-only-stores),
which is not a mode of the store but a different division of work.

## The KV store

`ctx.store` is scoped to your feature and the request's workspace. `putJson` /
`getJson` take a zod schema, so what you persist is validated both ways. Ideal
for lists, settings, small documents; the Counter example stores everything
this way and ships zero migrations.

## Your own tables

For relational data, declare tables and a repo:

1. SQL files in `src/server/migrations/`, numbered locally (`001_init.sql`),
   tables prefixed `ft_<slug>_`. DevEye applies them at boot, after its own,
   recorded as `<id>/<file>`. Never edit a shipped migration; add a number.
2. `serverEntry.createRepo(q)` builds your repo once per process; handlers get
   it as `ctx.repo`. Repos filter by `workspace_id` themselves, use `?`
   placeholders, and **never encrypt**: handlers pass values already sealed
   through `ctx.cipher()`.

```ts
// handler side
const sealed = await ctx.cipher().encrypt(apiKey); // 'server' tier
await ctx.repo.saveKey(ctx.workspaceId, sealed);
// reads: tryDecrypt returns null instead of throwing, for lists that degrade
```

`ctx.cipher('session')` is the session tier, under the same rule as the store.
Any other name throws: a module written for another SDK version never gets the
open tier in place of the one it asked for.

Migrations run at boot without a transaction: make every statement replayable
(guard on INFORMATION_SCHEMA, no-op branch), exactly like DevEye's own.

### Every query is bounded, and the host checks

A forgotten `AND workspace_id = ?` fails nowhere: the query just returns other
workspaces' rows. The host's `npm run check:queries` reads every query of an
installed feature that ships a `deveye-scope.json` and rejects one that names a
table without bounding it:

- a table that holds `workspace_id` needs a predicate on it, or the column in
  an `INSERT` list;
- a table a foreign key leads to such a table is bounded by that key, or by a
  join to rows already bounded;
- a bound in one branch of an `OR` bounds nothing;
- a filter built at run time goes in parentheses behind the workspace
  predicate (`WHERE workspace_id = ? AND (${filters})`): at the top level it
  could start with `OR`, so the whole condition stops counting.

What the schema does not say goes in `deveye-scope.json`, at the root of the
feature: `tables` (`account` with its columns, `child` with a parent no foreign
key declares, `instance` with a reason), `keys` (columns that designate a row
on their own: an unguessable token, a hostname the request brings) and
`exempt` (a function, by `file#function`, with a `kind` among `service`,
`instance`, `token`, `row`, `lookup`, `bounded`, `relay` and a reason). An exemption that no longer
covers anything fails the check.

```json
{
    "tables": {},
    "keys": {
        "ft_counter_pages": {
            "columns": ["public_ref"],
            "reason": "A page's public reference: whoever holds it reads the page."
        }
    },
    "exempt": {
        "src/server/repo.ts#listDue": {
            "kind": "service",
            "reason": "The scheduler reads what is due in every workspace."
        }
    }
}
```

### An intruder tries, and the host plays it

The check above reads your SQL. This one runs your commands: declare
`isolation` in your `e2e` entry and the host builds the scenario
`<your-id>.isolation`, played by two throwaway accounts. The victim seeds in a
shared workspace; the intruder attempts every probe from its own workspace,
then naming the victim's workspace, then as a member whose role grants
nothing. Every attempt must be refused with `forbidden` or `not_found`, no
answer may carry the canary, and the victim's reads must come back unchanged.

```ts
e2e: {
    scenarios: [],
    isolation: {
        sampleIds: { noteId: 1 },
        async seed(ctx) {
            const { note } = await ctx.send<{ note: { id: number } }>('x-counter.noteAdd', {
                title: `Note ${ctx.itemCanary}`,
                body: `Body ${ctx.canary}`
            });
            return { noteId: note.id };
        },
        reads: (ids) => [['x-counter.noteGet', { noteId: ids.noteId }], ['x-counter.noteList', {}]],
        probes: (ids) => [['x-counter.noteEdit', { noteId: ids.noteId, title: 'Intruder' }]],
        items: ['noteId']
    }
}
```

- A command whose only required fields are seeded ids (`{ noteId }`) is
  probed by the host on its own: write the others, with an input that would
  succeed for the victim. A probe refused for `validation` proves nothing.
- `ctx.canary` goes in everything you create; `ctx.itemCanary` only in what a
  shareable item shows. Once the item is closed to the intruder's role, no
  answer may carry it.
- `lenient` names a command that drops a foreign id instead of refusing it (a
  reorder), `exempt` one that takes an id and is not probed. Both take a reason.

Assert the block in a test of your own, no server needed:

```ts
import { isolationProblems } from '@deveye/types/sdk/server';

assert.deepEqual(isolationProblems(serverEntry.features, serverEntry.e2e!.isolation!), []);
```

It fails when a command that takes an id (`id`, `ids`, `…Id`, `…Ids`, or an
`access.item`) has neither a probe nor an exemption, or when a probe is not an
input its command accepts.

## The browser tier: what the server only stores

In the browser tier your **client** seals and opens, with a key the server
does not use, and your server keeps the result as it came. The password vault
works this way: one entry is one sealed cell, and the server knows a row's id,
workspace and date, nothing else.

```ts
// Client: one cipher per gesture, never kept around. Seal and send inside `withClientKey`.
await withClientKey(manifest, async (cipher) =>
    api.send('x-vault.add', { sealed: await cipher.seal(JSON.stringify(entry), 'entry') })
);
const cipher = await api.clientCipher();
const plain = await cipher.tryOpen(row.sealed, 'entry'); // null: this browser cannot open it

// Server: the cell as it came, after one check.
await ctx.clientTier.assertFresh(input.sealed);
await ctx.repo.create({ workspaceId: ctx.workspaceId, content: input.sealed });

// Server entry: what lets the host do the rest.
clientTier: { cells: [{ table: 'ft_x_vault_entries', column: 'content', label: 'entry', key: ['id'] }] },
```

**Who can read.** In a personal workspace whose owner turned password-based
encryption on, only the browser: the key exists wrapped under a key derived
from the password, which the server never receives. In a shared workspace, and
for an account without password encryption, the server keeps a copy of the key
and could read. `cipher.protection` tells which: `escrowed` when the server
holds a copy, `zeroKnowledge` when only this browser opens it, `endToEnd` in a
shared workspace whose members hand the key to one another. Say "the server
cannot read this" only on the last two, and say that the server holds the key
otherwise; `ClientProtectionNote` writes the right sentence for you. The code
path is the same in every case, the promise is not.

**Your side of it.**

- Ask for the cipher at each gesture (`api.clientCipher()`), and keep nothing:
  it opens the password prompt when the tab holds no key, and an account that
  asks for its password on every action is prompted there. For that account
  one prompt covers the commands in flight together, not the next one: ask for
  the cipher once per gesture, pass it to what the gesture reads, and send
  those reads at once rather than one after the other. It rejects with
  `UnlockCancelledError` when the prompt is dismissed. When the account has a
  recovery code that does not cover its keys yet, the person is asked to note
  a new one first and the call resolves once they have: what you sealed
  before would be lost with a forgotten password. You write nothing for it.
  `api.peekClientCipher()` never prompts and answers `null` instead: use it
  for what refreshes on someone else's gesture. With `{ reread: true }` the
  tab reads its keys again first, for a cell the cipher at hand did not open
  and that a key received since would.
- `{ scope: 'account' }` takes the account's own keys whatever workspace is on
  screen, for a command declared `access: { scope: 'account' }`.
- The `label` says what the cell holds in your feature. A cell sealed under one
  label does not open under another, nor in another feature. Nothing binds a
  cell to its row.
- `tryOpen` answers `null` for a cell this browser cannot open. Count those
  and say so; never show a row as empty. `isLost(blob)` tells the ones nothing
  will ever open again: a shared workspace gave the key up once no member held
  it any more. It is never true under an account's own keys: one lost with a
  forgotten password sealed nothing. Offer to delete
  what those held, and keep that deletion free of any unlock: the account may
  have no key left to give. A cell `tryOpen` refuses without `isLost` being
  true may open later, or on another device.
- Write through `withClientKey(manifest, run)`: `run` gets the cipher
  `clientCipher()` would give, seals and sends. A key can be renewed while a
  page is open (a member who held it lost access, and another member's browser
  drew the next one). The server then refuses the cell, the tab re-reads its
  keys, and `run` is called once more with the new cipher. Any other failure,
  and a second refusal, is thrown as it came. A `send` made outside it throws
  that refusal too, and the tab still re-reads its keys: the gesture done
  again goes through.
- `ctx.clientTier.assertFresh(blob)` throws `validation` for what is not a
  sealed cell and `conflict` for one sealed under a key that is no longer the
  current one, or that the account's recovery code does not cover yet (with
  the detail `staleKey`, which `isStaleKeyRefusal` from
  `@deveye/types` recognises). Bound the size yourself (`sealedCellSchema.max(...)` from
  `@deveye/types`), and keep a lock if you want one
  (`ctx.secrecy.isUnlocked()`): the vault neither lists nor writes on a locked
  session, although it could not read either way.
- `ctx.clientTier.current()` answers `{ kid, held }`: the key the tier seals
  under in this workspace (`null` while there is none), and whether the server
  keeps a copy of it. You need it only when you keep more under the tier than
  declared cells: refuse to create what you would call "end to end" where
  `held` is true, and compare `kid` with the one a key of your own was drawn
  under to know it must be drawn again (a member who lost access may have held
  it).

**On screen.** `<Term id='browserEncryption'>` explains "encrypted in your
browser" and its limit to the user. Put `<PlainHttpNotice className={…} />`
where you show this data: it renders nothing, except on a page served over
plain http, where the browser encrypts without its own protections, and then
it says so and advises https. If part of your screen works without this data,
do not prompt on mount: try `peekClientCipher()` first and offer an unlock
button, as the PDF workshop does for its saved signatures.

**What the declaration buys you.** From `clientTier.cells` alone the host
re-seals what a retired key sealed, opens the cells in the holder's data
export when it holds the key, and hands them to the holder's browser for the
export's companion file when it does not, in a personal workspace as in a
shared one sealed end to end. `from: 'server' | 'session'` is for
a column that existed before under one of the server's tiers: the host then
converts what is left of it, at boot where it holds the key, through the
account's browser where it does not. Each table listed here is one of yours,
in `accountExport.tables`, with the column among its `sealed` ones.

**A column that mixes tiers.** When only some rows of a column are browser
cells (a note that is private or not), say which with `where`, a literal SQL
condition of yours: `where: 'is_private = 1'`. The host then converts, re-seals
and exports those rows only, and your handlers store either a cell or a blob of
`ctx.cipher()` depending on the row. Compute on both sides with one pure
function of your contracts: the server summarizes what it can read, the browser
what it opens, and the two lists look the same.

**A key per item.** A declared column holds one cell per row. What is too
large or too scattered for that (a document stored as one blob, files in the
object store) gets a key of its own: `newItemKey(cipher, label)` from
`deveye-sdk-client` draws it in the browser and returns its cell, which you
store in a declared column, and `openItemKey(cipher, label, cell)` opens it
again (a test or an end-to-end scenario takes the same two from
`@deveye/types/crypto`, which expect the crypto provider first). Seal the parts
of the item under that key (`seal` gives text, `I1.<…>`; `sealBytes` gives bare
bytes, which `itemText` and `itemBytes` carry in a JSON field when the part is
not text: compressed, binary), each with a `label` (what the part is) and a
`bind` (which one, an id you store beside it): a part put in the place of
another, or in another item, does not open. The host re-seals the key cell
only, and the whole item follows.
Your server checks the shape (`isItemSealed`) and bounds the sizes, nothing
more. If you export that table yourself (`'custom'`), its cell goes neither
into the archive nor into the companion file: a key is of no use without the
parts, so your export says what becomes of the item. Your server counts it
(`ctx.leftToBrowser`) and your client opens it and writes it as a file
(`FeatureClient.accountExport`, see
[13-account-export](13-account-export.md#what-only-the-browser-can-open)).

**Items that copy.** If your items can be copied to another workspace
(`items.copy`, see the REFERENCE), name the browser tier in the tree:
`tier: { column: 'is_private', open: 0, client: 1 }`. You write nothing else.
The source hands the declared columns over still sealed, the browser of
whoever copies opens them and seals them again for the account they land in,
or leaves them in the clear where the destination has no browser tier of its
own (a shared workspace), which the confirmation says first. The host refuses
at boot a tree that names `tier.client` without a declared cell, and a
browser cell the tree would `redact`.

An item under a key of its own does not copy that way: re-sealing its key cell
would leave the copy under the original's key, and hand that key to the server
where the destination has no browser tier. Answer `byClient: true` from
`items.copy.plan` for such an item and write `carryItem` in your client entry:
the host reads no row, and gives your client the browser ciphers of both sides
(`ItemCarryContext`). You open the item here and write it there with your own
commands (`sendTo`), under a new key when `there` is given, in the clear when
it is `null`, then remove it here when `leave` is set, which is how such an
item changes workspace.

**What you give up.** The server can no longer read, validate, search,
aggregate or serve that data in the background. If any job of yours needs it
with nobody in front of the screen, it does not belong in this tier. What your
server derived by reading (a counter, a timestamp, a history line) your client
now computes and sends with the write, sealed or as a plain column a query
needs: your server can check its shape, not its truth, so keep there only what
the author alone is hurt by getting wrong.

**Testing.** `paperCell(plain)` and `readPaperCell(blob)` from
`@deveye/types/sdk/testing` make cells shaped like real ones without any
encryption, and `createTestContext({ clientKid, clientKeyHeld })` sets the
current key and whether the server keeps it. An end-to-end scenario gets
`ctx.clientCipher()`, the cipher the test account's own device would hold;
declared `passwordEncrypted`, it runs with an account whose key the server
does not keep, and `ctx.renewClientKey()` draws it a new one.

## Beyond strings: `ctx.keys`, and tickets

`ctx.cipher()` and the store encrypt strings. Three things they do not cover:

- **Finding a row by an encrypted value.** Encryption is not deterministic, so
  a name that must stay unique, or an author you group by, needs a digest in a
  column next to the ciphertext. Do not hash it yourself: a bare SHA-256 is
  recomputed by anyone who guesses the value. `ctx.keys.ref(purpose, scope,
value)` returns a keyed one (32 hex characters) that only the server can
  compute. `purpose` names the use, one per column; `scope` is what the value
  is unique within, the workspace id for an item's name, the item id for its
  child rows. The same value under two scopes gives unrelated digests, so a
  digest never follows an item elsewhere: declare the column in your item
  tree (`digests`, see the REFERENCE) and a copy lands with the destination's
  own, a move recomputes them (`rekeyItemDigests`), and your handlers compute
  the same value with `itemDigest`. Rows written before the column was keyed
  are rewritten once at boot by a data step (`dataSteps` on your server
  entry, `rekeyTreeDigests`): SQL alone cannot, it has no key.

    The host checks: one of its tests lists every `createHash(`, `crypto.hash(`
    and `subtle.digest(` of an installed feature, tests aside, and fails on any
    file your `deveye-digests.json` does not declare, with the number of calls
    and why a key would add nothing (`{ "allow": { "src/server/tokens.ts":
{ "count": 1, "reason": "…" } } }`). A random token, a file checksum, an
    ETag, what a third-party API requires: fine. The digest of a value you
    otherwise encrypt: use `ctx.keys.ref`.

- **Key material of your own.** A module that runs its own bulk encryption
  (files, streams) owns a raw symmetric key. `ctx.keys` (the same
  `SdkServerKeys` a service gets as `deps.keys`) wraps it under the server key
  (`sealBytes(raw, context?)` / `openBytes(sealed, context?)`, `context`
  binding the blob to its row, `<table>:<column>:<id>`, so a blob copied onto
  another row does not open) or derives one from it (`derive(salt, info,
length)`: HKDF over the server key, never stored anywhere, for material
  that must survive the database). Every column holding a sealed blob is
  declared in `sealed` on your server entry, or a rotation of the server key
  leaves it unreadable. Details and the unwrap-at-start pattern in
  [10-background-services](10-background-services.md#wrapping-key-material-of-your-own-depskeys).
- **A browser request without a session.** A download the browser must open
  natively, an OAuth consent that comes back through the provider: no header
  to add, so no session. `ctx.secrecy.ticket(payload, { ttlSeconds? })` mints
  a short-lived ticket, signed by the host and bound to the caller (their
  session, this workspace, your module); a public route of your service
  redeems it with `deps.secrecy.redeem(ticket)` and gets the caller's ciphers
  back, session tier included while their session is unlocked. The module
  never sees a session id nor a key. A consent that must end in the session
  that started it redeems its `state` with `ctx.secrecy.redeem` instead, from
  a command. See
  [10-background-services](10-background-services.md#tickets-a-public-route-acting-for-a-session).

## Files: the object store

Bytes too big for a table (a synced file, a backup archive) go to the host's
object store: `deps.objects(localDir)`, capability `'objects'`. The host decides
where they live: under `localDir` on its disk, or in the S3 bucket its operator
configured (`STORAGE_S3_*`), under a prefix of your module's own. Your code is
the same either way.

- A key is a relative path (`share-1/blobs/ab/cd/<hash>`): no leading `/`, no
  `..`. Store only the key in your tables, never where it resolves: the host
  can then move the whole tree to another disk or bucket without a row to
  rewrite.
- `put(key, bytes | stream)` and `putFile(key, localPath)` are atomic: a
  reader sees the whole object or none. `get(key, range?)` streams it back,
  `head` gives its size or `null`, `list(prefix)` walks a prefix,
  `delete` is idempotent, `deletePrefix('share-1/')` removes a whole tree.
- What cannot be written in one go (a partial upload resumed later, which is
  read back, truncated and extended) belongs in `spoolDir()`, a directory on
  the host's disk whatever the store, then `putFile` once finished.
- `ephemeralRoot()` gives the store's root when files written there would
  not last (inside a container, a directory on no mounted volume, wiped at
  the next redeploy), `null` otherwise. Refuse to write then, naming the
  variable that sets your `localDir`: the files would vanish without a word.
- `kind` says `'s3'` when every byte read costs egress: skip what rereads
  everything in the background there (a periodic integrity scan), the
  provider checks its objects itself.
- Encrypt before you store: the store keeps bytes as given. Wrap your own key
  with `deps.keys` (above), or derive one with `keys.derive`. The `DEVB`
  container of `@deveye/types/sdk/server` does the sealing: `sealStream` on
  the way in, `openSealedStream` for the whole file, `openSealedRange` for an
  HTTP range (it reads only the header and the chunks that hold it), and
  `sealedSize` for the bytes it takes on the store.
- Serving a file: `contentDisposition(name, 'attachment' | 'inline')` writes
  the header safely for any name, and `parseByteRange(req.headers.range,
size)` reads a `Range` request (`null`: a plain 200, `'unsatisfiable'`: a
  416).

In tests, `createTestServiceDeps` hands out a `memoryObjectStore()` from
`@deveye/types/sdk/testing`; pass `{ objects }` to share one with your
assertions.

## Uninstall

A module that declares migrations must also ship their destructive mirror:
`src/server/uninstall.sql`, dropping every table the migrations created
(`DROP TABLE IF EXISTS ft_<slug>_...;`, idempotent, so a failed cleanup can
simply be re-run). DevEye's `scripts/uninstall-feature.ts` executes it when an
administrator removes your module, then cleans everything the app stored FOR
you (KV rows, migration records, notification channels and routes, role
grants, placed tiles). The file may only touch your `ft_<slug>_` prefix:
both that script and `gen:features` refuse anything else. No migrations, no
tables, no `uninstall.sql` needed: the app side is cleaned either way.
