# Client

Your client entry exports your components and a few options:

```ts
export const clientEntry: FeatureClient = {
    Widget,                 // the card body on the grid: NO props
    Full,                   // the expanded view: FeatureViewProps, i.e. { closeFeature }
    Art,                    // the vignette of your card in the add market: SVG children
    settingsPanels: {...},  // one panel per settings tab that needs one
    cacheDurationMinutes: 10
};
```

Everything imports from **`deveye-sdk-client`**: the UI kit (Button, Dialog,
TextInput, SegmentedControl...), the data hooks, the live hooks, the
permissions hook. Nothing else of the app is API. The typed portrait of that
barrel ships with `@deveye/types` (`src/sdk/client-ambient.d.ts`) and DevEye's
own CI checks the real barrel against it; this repo pulls it into the
standalone typecheck via one `include` entry in `tsconfig.json`.

## Data: declare, mutate, it refreshes

```ts
const api = featureApi(manifest); // typed by your manifest's commands

function useCounter() {
    return useResource(
        'x-counter.state', // your resource key
        () => api.send('x-counter.state', {}),
        'Le compteur est injoignable.'
    );
}
```

`useResource` re-runs on mount, on socket reconnect, and whenever the key is
invalidated. After one of your own writes, call `invalidate('x-counter.state')`
for an instant local refresh; other members get theirs through the live topic
(your `mutates: true` commands trigger it server-side). There is no polling
anywhere, and no cache to manage.

The card and the full view share the same hook, so they always agree.

A few escape hatches for less ordinary commands:

- `api.send(name, input, { timeoutMs: 30_000 })` stretches the wait for a
  command that queries a slow third party; the default socket timeout stays
  for everything else. `onProgress` receives what the handler reports through
  `ctx.progress`, and each update restarts the wait: the timeout bounds the
  command's silence, not its duration. A gesture long enough to report
  progress belongs in [`runTask`](#long-operations), which wires both.
- A command that reads `'session'` data can answer `locked`. Wrap the call in
  `withSecrecy(() => api.send(...))` to retry once after the global unlock
  prompt, or read `useSecrecy()` and render locked rows as such (see
  [04-storage-and-encryption](04-storage-and-encryption.md)).
- `api.clientCipher()` is the browser tier: your client seals what the server
  must not read, and opens it back (see
  [04-storage-and-encryption](04-storage-and-encryption.md#the-browser-tier-what-the-server-only-stores)).
  Ask for it before each gesture rather than keeping it: that call is what
  prompts for the password when the tab holds no key.
- The error a command rejects with is a `WsError` (exported by the barrel,
  `instanceof` works): `code` is the protocol code (`locked`, `forbidden`,
  `not_found`, `validation`, `conflict`, `timeout`...), `details` carries the
  validation breakdown when there is one. `humanizeError(e, fallback)` turns
  the common codes into a sentence (`errorNote` builds on it); read `code`
  yourself when your feature knows better (Mail tells an expired mailbox
  authorization from a sealed session, and spells out which field a
  validation refused), and pass that code along in the note.
- `touchSecrecy()` keeps the unlocked session alive during a long operation
  the user is watching (a mailbox sync). `withSecrecy` already touches after
  every successful call, so most features never call it directly.
- `useSecrecyHold(active)` holds the session unlocked while one screen of your
  view needs it (an item the browser sealed, open for editing), as
  `holdSecrecy` on the client entry does for the whole view.

## Showing a failure

Every failure your screens show goes through `ErrorNote`, the banner the
whole app shares. It takes a note, `{ message, code }`: `useResource` hands
you its `error` already in that shape, and `errorNote(e, fallback)` builds one
from anything a `catch` receives.

```tsx
const { data, error } = useCounter();
const [clickError, setClickError] = useState<ErrorNoteInput | null>(null);
// ...
catch (e) {
    setClickError(errorNote(e, 'Le clic n’a pas abouti.'));
}
// ...
<ErrorNote note={error} />
<ErrorNote note={clickError} />
```

The code decides what the banner offers. A refusal that explains itself
(`validation`, `conflict`, `forbidden`, `not_found`, `locked`,
`rate_limited`, `quota_exceeded`, `maintenance`, an expired session, a dropped
connection) shows its sentence and nothing else. Any other failure
(`internal`, `timeout`, no code at all) also offers a **Signaler** button,
when the instance takes reports, that opens the report form primed with the
message: nobody on the user's side can fix it, so it must at least reach the
administrator.

So keep the code honest on both sides:

- Server side, a failure the user's side explains (their host unreachable,
  their token revoked, their agent offline, a provider refusing them) throws a
  code that speaks for itself, `conflict` or `validation`, with a readable
  sentence. Keep `internal` for what only the instance can fix.
- Client side, a check you run before sending (a required field, a file too
  big) builds its note with the matching code:
  `{ message: 'Le nom est requis.', code: 'validation' }`.

Wherever you write `<ErrorNote>`, the banner shows at the top of its frame,
full width: under your view's `StickyHeader`, under a dialog's title (the
settings shell included), and it stays there while the content scrolls. A
view without a `StickyHeader` keeps it in place. `inline` keeps it where it is
written: for the failure of one row among others (a history entry, an
upload), which the top of the frame would cut off from its row.

Your repair actions (retry, open the settings) go as children, before the
report button; `onDismiss` adds a close button at the end, on the same line.
A field's own error (`<TextInput error=...>`) stays a string: it is about what
was typed, and the field shows it underneath, so write a sentence. `invalid`
turns the field red without a message, when your screen renders one itself. A state read from your data (a monitor that is down, the last sync
error) is not a failure of the screen, and keeps its own rendering.

## Long operations

A gesture that lasts (deleting a large item, a restore, a conversion) goes
through `runTask`. It opens a dialog the person can **minimize**: the
operation keeps running and moves to the operations area of the top bar, which
shows its progress, then its outcome. Never build a blocking wait dialog of
your own.

```tsx
await runTask(
    {
        feature: manifest.id,
        itemId: counter.id,
        subject: counter.name,
        key: 'reset',
        title: 'Remise à zéro du compteur',
        description: 'Chaque clic enregistré est effacé.',
        done: 'Compteur remis à zéro.',
        failed: 'Remise à zéro impossible.'
    },
    (task) => api.send('x-counter.reset', { id: counter.id }, task.sendOptions)
);
```

- The promise resolves and rejects like your work, so the code after the
  `await` (reload, write a note) stays as it was. If your screen was closed
  meanwhile, those writes do nothing and the panel carries the outcome: `done`
  on success, `failed` on failure (the fallback of `errorNote`, or a function
  returning the whole note).
- `title` is a noun phrase; `subject` names what it acts on, so two rows with
  the same title can be told apart.
- `task.sendOptions` goes to THE command that is the operation: it marks the
  command so the server follows it, wires its `ctx.progress` updates and keeps
  the workspace the operation started in. A followed command never times out
  once sent, survives a dropped socket or a reload, and shows in the
  account's other tabs, where its row can be dismissed but not cancelled. A
  sequence of commands driven by the browser, or work done in the tab (an
  upload, a worker), is a `local: true` operation that reports through
  `task.report({ value, step })`; it lives and dies with its tab, and closing
  the tab asks first. Report as often as you like: at most ten updates a
  second are published, the last one always.
- Only strings travel to the other tabs: a `done` or `failed` given as a
  function shows there as a default sentence.
- `key` names the kind of operation: two with the same feature, workspace,
  item and key never run together, the second one rejects with a `TaskError`
  `conflict`.
- `useTasks({ feature, itemId?, key? })` returns what is running for your
  feature in the active workspace, whichever screen started it, in this tab
  or in another one of the account. Disable the
  conflicting actions with it and draw `<TaskProgress task={task} />` in
  place: the top bar sits under the veil of any open dialog, so a screen
  living in one must show the progress itself. A screen remounted while an
  operation runs finds it there, and reloads its list when it ends.
- `minimizable: false` keeps the dialog blocking, for a step whose follow-up
  needs the person (a confirmation, a navigation). `dialog: false` skips the
  dialog: the operation goes straight to the panel.
- `const runTask = useTaskRunner()` gives the same function for a wait your
  screen already draws (a busy button, a bar of its own): no dialog, and
  nothing in the area while the screen is mounted. If it unmounts before the
  end, the operation moves to the area, which carries the outcome instead.
  Use it for a gesture that usually takes seconds but may take a minute.
- `onDetach` runs once, the first time the dialog is minimized. Close the
  sheet of an item that is going away there (`gone()` in a settings panel)
  as well as at the end, guarded so it runs once.
- `cancel` offers "Annuler": make `run` reject when it is called. The
  operation then leaves without an outcome and rejects with a `TaskError`
  `cancelled`, which your `catch` ignores.
- When the server no longer knows the operation (it restarted, or the page
  came back too late for the answer), the promise rejects with a `TaskError`
  `lost`; `closed` and `timeout` mean the command could not leave. Each
  carries a sentence that says what to do, which `errorNote` keeps.
- In a personal workspace whose owner turned password encryption on, the
  server keeps nothing of an operation: only the page that started it follows
  it, and a reload loses sight of it.

## Talking to a device

`commandsApi(commands)` is `featureApi` for any list of contracts. Its use is
the agent transport, `commandsApi(agentCommands)`: the
`agent.*` commands of `@deveye/types` (files, terminal, logs, packages, power,
lifecycle, live metrics subscription), typed like your own and authorized
under the workspace's `devices` right.

- Build it with your own import of `@deveye/types`: the barrel cannot hand it
  out ready-made, the type identity depends on who resolves the package.
- Deferred answers arrive through `onServerEvent`, not as the call's result.
- `acquireMetrics(deviceId)` counts the live subscriptions to a device, so two
  consumers on one socket never unsubscribe each other. Release what it
  returns.
- `joinPath` and `isWinPath` handle device paths as the agent reports them.
- `safeHref(url)` is what goes into an `<a href>` fed by data: it returns the URL
  only when it is http(s) or mailto, `undefined` otherwise (a `javascript:` URL
  from a remote feed must not become a clickable link).
- `randomUuid()` is how you get an id (an `opId`, a React key): call it instead
  of `crypto.randomUUID`, which only exists over HTTPS or on localhost and is
  missing on an instance served in the clear on a LAN address.
- `copyText(value)` writes to the clipboard and answers whether it worked, so a
  refusal is shown rather than swallowed. Same reason: `navigator.clipboard` is
  secure-context only, and the helper carries the fallback.

## HTTP, for what cannot ride the socket

Two gestures for the routes that stay HTTP because they serve binaries:

- `httpGet(path, schema)`: authenticated as the session is, an expired access
  token is renewed and the call replayed once.
- `httpFetch(path, init)`: the same, for a response that is not the JSON
  envelope (a download). It returns the raw `Response`.

Pass a path, never an absolute URL, and never a bare `fetch('/api/...')`: the
active workspace may live on a remote DevEye instance, and only these two reach
the right server with the right credentials.

`APP_VERSION` is the DevEye version the interface was built from, what an
agent's reported version is compared against.

## The rest of the barrel

Everything below comes from `deveye-sdk-client`, and nothing else of the app
is API.

**Dialogs and popups**

- `Popup`, driven by `OpenPopup(id, input)`, which resolves with what
  `ClosePopup(id, result)` passes: the app's imperative dialog layer.
- `DialogCancelButton` for a Dialog footer, `openInfo` for an "i" explainer.

**Cards and lists**

- `CountWidget` + `useWorkspaceCount`: a home card showing a plain count from
  one of your `.count` commands.
- `useDragReorder`: the app's one reorder gesture (a handle per row, an
  insertion bar the hook positions itself). Its `into` option also lets a row
  be dropped on another one, to nest it.
- `UsageMeter`: the quiet gauge of a quota in your header (`used`, `limit`,
  `label`), the same count as the refusal, leading the owner to the plans.

**Files**

- `Dropzone` (a button that opens the picker, dropping being a shortcut;
  `multiple` takes several files and whole folders), `useFileDrop` to make
  any element a drop target, `pickFiles({ multiple, folder, accept })` for
  the system picker from your own button. Each gives `PickedFile`s: the file
  and its relative path.
- `uploadFile(url, file, onProgress)` POSTs the raw bytes to a `postStream`
  route with progress and `abort()`; `saveFrom(url)` downloads an attachment
  without leaving the page.

**People**

- `useWorkspaceMembers()`: the members of the active workspace as the session
  lists them (empty before it answers, never `null`), to put a face on "who
  did what" in a history list.
- `Avatar`: one member's identity dot, their avatar or the default picture
  until they upload one. `user` may be `undefined`: a deleted account must not
  break a row.
- `userColorVar(color)`: the CSS variable of an account colour, to paint
  something else in it (a dot in a legend, a point on a chart). The same one
  live presence uses.
- `useColorScheme()`: `'dark'` or `'light'`, the theme on screen. CSS follows it
  by itself; code that reads tokens from JS (a canvas, a third-party library
  given colours once) re-reads them when it changes.
- `useCurrentUser()`: who is signed in (`null` before the session answers; in
  practice it has answered before any feature mounts), for a thread that must
  not list its own author among the people typing.

**Images**

- `fileToSquareDataUrl(file, { size, maxLength })` turns an image input into a
  bounded square data URL, stored inside the row like its title (a project's
  icon). `ACCEPTED_TYPES` and `MAX_INPUT_BYTES` say what it takes.

## Offering components to the host: `providers`

The client twin of a service's `providers`: an app screen sometimes composes a
module's components (Projects shows the availability strip of a linked Uptime
service). The contract is published in `@deveye/types/sdk` (a key in
`providers.ts`, the component types in `sdk/client.ts`); the module fills it
on its client entry, `providers: { [KEY]: {...} }`; the app looks it up at
render time and degrades cleanly when the module is absent. Like the server
side, you can only fill a contract the host already knows.

The consuming side is `moduleClientProvider<T>(KEY)` from the barrel, the
client twin of `ctx.providers.get`: it answers `undefined` when the module
that fills the contract is not installed, and it is on you to degrade (the
Git tab of a project shows bare repository ids and a sentence saying the
module is absent, never a blank). Look it up at render time, in the
component that needs it: it is a registry read, not a hook.

The app itself consumes one this way: `DEVICES_CLIENT_PROVIDER`
(`DevicesClientProvider` in `sdk/client`) is what the Devices module offers
the home and the topbar, `useDevices()` (the workspace's devices as a live
store, `{ devices, loading, error }`, each device an `SdkDeviceSummary`:
`id`, `name`, `online`, `status`, `platform`), `refreshDevices()`,
`resetDevices()` and `DeviceWidget` (the tile). Without the module the home
places no device. The
barrel's `useDevices()` is that provider's hook with an empty, loaded,
error-free fallback: what a module lists to pick a machine (Backup,
CloudSync).

**Sealing for a machine.** Every device has a key pair; what you seal for its
public key opens on that machine alone. Take the key from
`trustedDeviceKey(deviceId)`, never from a command of your own: it remembers
the first key this browser saw for the device and refuses, with `conflict`,
one that changed until someone says they compared it. Show
`<DeviceKeyCheck deviceId={…} />` next to the gesture: it prints the key's
fingerprint, the same twenty characters `deveye-agent status` prints on the
machine, and carries the "I compared it on the machine" button. The server
is the party this protects from, so nothing of it is stored there.

**Talking to a machine.** `openAgentChannel(request)` opens an encrypted
channel to a device's agent, under that same trusted key: what you `send` and
what `onMessage` hands you is sealed in the browser and on the machine, and
the server relays it unread. The channel is opened by a core command that has
the server sign an order for the agent (a terminal, `agent.termOpen`): your
`open` callback sends it with the `channelId` and `opening` it is given and
returns the agent's `answer`. Each end sends only what the other granted, so
return a promise from `onMessage` while you are not ready for more: the
machine waits. `onClose(error)` tells a session that ended (`null`) from one
that was cut. A device's files already come that way: `deviceFiles.list`,
`analyze`, `search`, `download` and `put` each open their own channel and
return a promise. A large download is written to the browser's private storage
as it arrives, where there is one, instead of being held in memory: save the
`Blob` it resolves with, or read it in slices rather than whole. A device's
logs come the same way: `deviceLogs.sources` and
`deviceLogs.query`, whose source, filter and lines the server never sees. Put
`<DeviceChannelNote deviceId={…} />` on the screen that
talks over a channel: it says the exchange is encrypted all the way to the
machine, and whether its key was compared.

## The widget

No props, half the size, seconds of attention: show the one number or line
that makes the card worth placing. `manifest.tile.compact` halves its height
if that suits it.

## The market vignette (`Art`)

Export an `Art` component to draw your card in the add market and on your
"About" sheet. Return SVG CHILDREN, not an `<svg>`: the host supplies the
frame, a 160 x 90 viewBox whose useful area runs from x 16 to 144, centred on
y 45, so every vignette shares one set of margins. Colour with the theme's
variables (`var(--accent)`, `var(--text-muted)`), never a literal: an accent
colour is per-workspace, and a hardcoded one ignores the theme. Draw the shape
of your screen, not your icon enlarged: a market card is a preview, not a
logo. Without it the host draws a neutral module mark. See
`src/client/Art.tsx`.

## The topbar mini-widget (optional)

Declare `topbarWidget: { description: '...' }` in the manifest and export a
`TopbarWidget` component from the client entry: members can then pin it to the
navbar, next to the native status widgets. It renders inside the host's status
chip (frame and tooltip provided), so keep it to a glyph and a number.

It receives **no props, on purpose**: that is the security contract. The host
hands it nothing (no other feature's data, no workspace internals); everything
it shows must come through your own feature's commands, which the server
authorizes against the caller's grants. The host also only offers and mounts
it for members whose role grants your feature. Freedom inside the box, nothing
outside it.

## The full view

Opened when the card expands. `cacheDurationMinutes` decides how long it stays
mounted (state preserved) after closing: `0` unmounts immediately, omit for
forever. `holdSecrecy: true` keeps the password-encryption session alive while
open, if you read `'session'` data.

Hooks into the host from there: `openFeature(feature, itemId?)` opens
another feature of the active workspace, on one of its items when `itemId` is
given (the host's teleport, for a "see this project" link);
`handFileTo(feature, file, purpose?)` hands a `File` to another feature and
opens it, and `useHandedFile(feature, cb)` picks it up on the receiving side
(the parcel waits in memory, is taken once, and never outlives the page;
`purpose` says what to do with it, in the recipient's own terms); and
`useRequestPopupWidth(px | null)` asks the feature popup for a wider frame
while the calling component is mounted (a table explorer in expanded mode).

The popup is the scroll container: your root takes `min-height: 100%`, never
its own `overflow`, or it reopens scrolled. Its first child is the header,
wrapped in `StickyHeader` with the tab bar right under it if there is one: the
band stays at the top while the content scrolls, on an opaque background, and
draws a line once stuck. Keep your header's layout class on the element inside;
a `className` on the band itself sets its layout when it holds tabs too, and
`padding-bottom: 0` when that tab bar draws its own bottom border. The band
publishes its height as `--sticky-head` on its parent, the view's root: a sticky
band of your content sits under it with `top: var(--sticky-head, 0px)`.

```tsx
<div className={styles.root}>
    <StickyHeader>
        <header className={styles.header}>
            <h2 className={styles.title}>{manifest.label}</h2>
            <FeatureSettingsButton scope={{ kind: 'feature', feature: 'x-counter' }} />
        </header>
    </StickyHeader>
    {/* the content */}
</div>
```

## Styles

CSS modules, with DevEye's design tokens (`var(--accent)`, `var(--space-sm)`,
`var(--text-secondary)`...): your feature follows the user's theme for free,
light or dark. Never hard-code colors: a literal is only right in one of the
two. Commit the `.d.ts` next to your `.module.css`.
