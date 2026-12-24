# API reference

The surface, type by type. Sources of truth: `@deveye/types/sdk` (shared),
`@deveye/types/sdk/server`, `@deveye/types/sdk/client`, `@deveye/types/sdk/testing`,
and the app-provided `deveye-sdk-client` module.

## `@deveye/types/sdk`

- `FeatureManifest`: the declaration; see [02-manifest](02-manifest.md).
- `calendarDaySchema(message?)`: a `YYYY-MM-DD` string that names a day that
  exists, within what a `DATE` column holds; `isCalendarDay(text)` is the
  test alone. A bare pattern accepts `2026-99-99`, which then fails on the
  column as a server error instead of a refused input.
- `ManifestCommand`: `{ command, input, output }`, zod both ways.
- `ExtraPermissionSpec`: `toggle` or `choice` (2..5 options, least-privileged
  `default`, explicit `ownerValue`). `MAX_EXTRA_PERMISSIONS = 10`.
- `FeatureQuotaSpec`: `{ key, label, unit?: 'bytes', stock?, perOperation? }`,
  the element of the manifest's `quotas`; `MAX_FEATURE_QUOTAS = 8`. See
  [12-quotas-and-account](12-quotas-and-account.md).
- `NativeCapability`: `'notify' | 'mail.accounts' | 'members.read' |
'workspaces.read' | 'devices.read' | 'telemetry.read' | 'agents' |
'routes.public' | 'live.publish' | 'accounts.read' | 'accounts.usage' |
'accounts.mail' | 'objects' | 'geoip'`; `'telemetry.read'` and `'agents'` are
  reserved to native-id modules (`validateManifest` refuses them on an `x-`
  id).
  `'workspaces.read'` lists every workspace of this DevEye and refuses anyone
  but a global administrator. `'accounts.usage'` reads what an account uses of
  every limit of the instance (its own, or anyone's for a global administrator).
  `'accounts.mail'` emails an account at its own
  address (`deps.accountMail`, see
  [12-quotas-and-account](12-quotas-and-account.md)). `'routes.public'` opens sessionless HTTP routes
  (`FeatureService.publicRoutes`, see
  [10-background-services](10-background-services.md#public-http-routes-publicroutes)).
  `'live.publish'` pushes frames of your own to the workspace's connected
  members (`ctx.live.publish`, `deps.live.publish`, see
  [09-live](09-live.md#pushing-your-own-frames-livepublish)). `'objects'`
  opens the host's object store (`deps.objects`, see
  [04-storage-and-encryption](04-storage-and-encryption.md#files-the-object-store)).
  `'geoip'` gives the country of a client address (`deps.geo`), from a
  database the host downloads and refreshes only while an installed module
  declares it (see
  [10-background-services](10-background-services.md#who-visits-depsgeo-and-the-visitor-helpers)).
- `CrossTopicInvalidation`: `{ topic, keys }`, the element of the manifest's
  `alsoInvalidatedBy` (a native topic, a subset of `resources`; at most 4).
- `AdminTabSpec`: `{ id, label, moderation?: true }`, the element of the
  manifest's `adminTabs` (ids unique, the shape of an extra permission key,
  each with its component in `FeatureClient.AdminTabs`): your tabs in the
  feature administration popup, a `moderation` one open to moderators too; see
  [12-quotas-and-account](12-quotas-and-account.md#administration-tabs).
- `FeatureManifest.topics`: `{ id, keys }[]`, secondary live topics of your
  own (`id` prefixed by your feature id and different from it, `keys` a
  subset of `resources`), beaten by `mutates: ['<topic>']` or
  `live.changed(ws, ['<topic>'])`; see
  [02-manifest](02-manifest.md#secondary-topics-of-your-own).
- `SettingsTab` (`'general' | 'sources' | 'domains' | 'notifications' | 'permissions' | 'sync' | 'encryption'`;
  `'sync'` and `'encryption'` are item-scope tabs, `'domains'` a feature-scope
  one that requires the manifest's `domains: { hint, service, placeholder?, removal?, web? }`), `CustomTabRef`
  (`{ id, label, icon?, requiresWrite? }`; `requiresWrite` drops the tab
  without write access, for one holding nothing but gestures),
  `FeatureCategory`, `FeatureLink` (`{ to, what }`, `MAX_FEATURE_LINKS = 8`).
- `validateManifest(manifest)`: throws with a named reason.
  `externalDescriptorOf(manifest)`: the registry descriptor the app's screens
  read off an external module's manifest. `resolveExtras(specs, isOwner,
granted)`: the runtime rules of extra permissions (an `ExtrasResolver`,
  `canExtra` / `extraValue`), shared by the app and the test harness.
- Ids: `EXTERNAL_FEATURE_ID_PATTERN` and `externalFeatureIdSchema`
  (`/^x-[a-z][a-z0-9]{1,24}$/`), `featureIdSchema`, `workspaceFeatureIdSchema`,
  `isExternalFeatureId`, types `ExternalFeatureId`, `FeatureId`,
  `WorkspaceFeatureId`; `featureAccessSchema` / `FeatureAccess`
  (`'read' | 'write'`).
- The look of a public page: `DEVEYE_ICON_PATH` (`/deveye-icon.png`, DevEye's
  icon, served on every listener and customer domain), `PAGE_THEMES` /
  `PageTheme`, `PageThemeChoice` (`'auto'` included) and
  `pageThemeChoiceSchema`, `PAGE_ACCENTS` (the eight account colours),
  `pageAccentSchema` (an account colour's name, a `#rrggbb`, or `''` for the
  page's own accent), `resolvePageAccent(raw)`, `accentInk(hex)`,
  `accentSoft(hex, theme)`; see
  [11-cookbook](11-cookbook.md#serve-something-on-the-customers-own-domain).
- `deviceRelayOptionSchema` / `DeviceRelayOption` (`{ id, name, online,
blocked }`): a device as a module's form offers it for reaching a service
  through its agent, what `relayDeviceOptions` returns and `DeviceRelayField`
  shows; `blocked` says what keeps the caller from choosing it, `null` when
  nothing does.
- Provider contracts: a named key a module fills so another module, or the app
  itself, can use what it owns without importing it. Server side under
  `FeatureService.providers`, read with `ctx.providers.get` /
  `deps.providers.get`; client side under `FeatureClient.providers`, read with
  `moduleClientProvider`. Absent module, `undefined`, degrade cleanly. See
  [10-background-services](10-background-services.md#offering-a-contract-to-the-host-providers).

### Server contracts (`sdk/providers.ts`)

| Key                                      | Contract                      | What it hands over                                                                                                                                                                                                                                                                                                                       |
| ---------------------------------------- | ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `'cloudsync.backup'`, `'hosting.backup'` | `TreeBackupProvider`          | `list`, `find`, `entries`, `open`, `authorize` (who may read the files, without a session): a file tree the Backup feature archives as a plain `tar`; rows `TreeBackupRoot`, `TreeBackupEntry` (`size` exact, `mtime` in milliseconds, `ref` handed back to `open`)                                                                      |
| `'mailserver.backup'`                    | `MailServerBackupProvider`    | `listMailboxes`, `findMailbox`, `folders`, `messages` (paged by uid), `open` (`null` once expunged), `authorize` (who may read the mail without a session); rows `MailBackupMailbox`, `MailBackupFolder`, `MailBackupMessage`                                                                                                            |
| `'database.backup'`                      | `DatabaseBackupProvider`      | `listDatabases`, `findDatabase`, `openAccess`, `authorize` (who may read the data, without a session); `DatabaseBackupCandidate`, `DatabaseBackupAccess` (an open access, `close()` releases the tunnel)                                                                                                                                 |
| `'database.measure'`                     | `DatabaseMeasureProvider`     | `measure(databaseId, workspaceId, queries)`: single-value queries run in a read-only transaction against a database visible from the workspace, in one session; one `DatabaseNumberOutcome` `{ value, error }` per query, `null` when the database is not visible there. `authorize` (may this member query it: the right to explore it) |
| `'mail.transport'`                       | `MailTransportProvider`       | `listSenders`, `isReady`, `send`: how an email alert leaves; `MailSender`, `MailTransportMessage` (`to`, `subject`, `text`, `html?`, `attachments?` of `MailAttachment`)                                                                                                                                                                 |
| `'sentinel.agentConfig'`                 | `SentinelAgentConfigProvider` | `configFor(deviceId)`: what Sentinel adds to the config pushed to an agent; `SentinelAgentConfig`, `DEFAULT_SENTINEL_INTEGRITY_MINUTES`                                                                                                                                                                                                  |
| `'audience.self'`                        | `AudienceSelfProvider`        | `createSite`, `declareForm`, `findByKey`, `ingest`: the app reports its own usage and measures its public faces into an Audience site; `AudienceSelfSite`, `AudienceSelfEvent`, `AudienceSelfFormField`                                                                                                                                  |
| `'projects.usage'`                       | `ProjectsUsageProvider`       | `usageOf`, `countByItem` (which projects link an item of yours), `detach` (drop every link of an item that left the workspace), `linkTargets` (the workspace's projects an item can be attached to, `ProjectLinkTarget`), `link`, `unlink`, `recordEvent` (one timeline line), `applyVersion`; `ProjectUsage`                            |
| `'invoicing.ledger'`                     | `InvoicingLedgerProvider`     | `version`, `payments`, `clientNames`, `receivables`, `profile`: the payments Invoicing recorded and the invoices still waiting for one, for a ledger that mirrors them; `InvoicingLedgerPayment`, `InvoicingLedgerReceivable`                                                                                                            |
| `'account.plan'`                         | `AccountPlanProvider`         | `planFor(userId, { fresh? })`: the account's `AccountPlan` (`id`, `label`, `limits` by `<featureId>.<quotaKey>`, `priority`, `trialEndsAt?`, `changesAt?`), what bounds every quota; offered by a billing module, absent on a self-hosted instance where everything is unlimited; `isPaidPlan(plan)`                                     |
| `'uptime.items'`                         | `UptimeItemsProvider`         | `exists`, `labelOf`                                                                                                                                                                                                                                                                                                                      |
| `'git.items'`                            | `GitItemsProvider`            | `exists`, `labelOf`                                                                                                                                                                                                                                                                                                                      |
| `'deploy.items'`                         | `DeployItemsProvider`         | `exists`, `labelOf`                                                                                                                                                                                                                                                                                                                      |
| `'database.items'`                       | `DatabaseItemsProvider`       | `exists`, `labelOf`                                                                                                                                                                                                                                                                                                                      |
| `'audience.items'`                       | `AudienceItemsProvider`       | `exists`, `labelOf`                                                                                                                                                                                                                                                                                                                      |
| `'hosting.items'`                        | `HostingItemsProvider`        | `exists`, `labelOf`                                                                                                                                                                                                                                                                                                                      |

The six `*.items` contracts share one shape: `exists(itemId, workspaceId)`,
asked before linking an id a client sent: true for an item visible from that
workspace, its home or one it is projected into (an id visible nowhere here
can neither be linked nor leak its existence); and `labelOf(itemId,
workspaceId)`, the item's name, resolved by the provider under its home's
open cipher, `null` when it is gone. Projects consumes all six and publishes
`'projects.usage'` in return; the app calls its `detach` whenever an item
stops being visible from a workspace (deleted, moved, projection withdrawn).

### Client contracts (`sdk/client.ts`)

| Key                  | Contract                  | What it hands over                                                                                                                                                                                                                                                         |
| -------------------- | ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `'devices.client'`   | `DevicesClientProvider`   | `useDevices()`, `refreshDevices()`, `resetDevices()`, `DeviceWidget`, over `SdkDeviceSummary` rows (`id`, `name`, `online`, `status`, `platform`)                                                                                                                          |
| `'uptime.client'`    | `UptimeClientProvider`    | `listServices`, `summarize`, `useServiceHistory`, `StatusBars`, `Ratios`, `ServiceDialog`; `UptimeLinkedService`, `UptimeHistoryPoint`, `UptimeHistoryResolution`                                                                                                          |
| `'mail.client'`      | `MailClientProvider`      | `listSenders()` (the ready senders an email channel picks from), `findByAddress(address)` (the account already holding a mailbox, or null) and `AccountDialog`, the feature's own account form, which a `prefill` (`MailAccountPrefill`) opens filled in and ready to save |
| `'git.client'`       | `GitClientProvider`       | `listRepos`, `summarize`, `LinkedRepo` (the whole linked-item block, rendered inside a project's tab), `RepoDialog` (several repositories at once: `onSaved` receives every id added); `GitLinkedCandidate`                                                                |
| `'deploy.client'`    | `DeployClientProvider`    | `listTargets`, `summarize`, `LinkedTarget`, `TargetDialog`; `DeployLinkedCandidate`                                                                                                                                                                                        |
| `'database.client'`  | `DatabaseClientProvider`  | `listDatabases`, `summarize`, `LinkedDatabase`, `DatabaseDialog`; `DatabaseLinkedCandidate`                                                                                                                                                                                |
| `'audience.client'`  | `AudienceClientProvider`  | `listSites`, `summarize`, `LinkedSite`, `SiteDialog`; `AudienceLinkedCandidate`                                                                                                                                                                                            |
| `'hosting.client'`   | `HostingClientProvider`   | `listPacks`, `summarize`, `LinkedPack`, `PackDialog`; `HostingLinkedCandidate`                                                                                                                                                                                             |
| `'invoicing.client'` | `InvoicingClientProvider` | `recordPayment({ docId, paidOn, amountCents, reference })`: a bank transfer recorded on an invoice under the caller's session, with Invoicing's own rights, audit and notice                                                                                               |

The five `*.client` contracts of linkable features (Git, Deploy, Databases,
Audience, Hosting) share one shape: the workspace's items to pick from, the
block that renders one in full inside a project's tab, the feature's own
creation dialog, so a project never reimplements a reduced form of it, and
`summarize(ids)`, which Uptime's contract carries too: the items as
`SdkTileSummary` rows (`{ itemId, title, metrics, unavailable? }`, each metric
an `SdkTileMetric` `{ key, label, value, tone? }` the module formats itself)
for a project's dashboard tile, in one round trip whatever their number; an id
the caller cannot read, or that is gone, comes back `unavailable`, never as a
throw.

## `@deveye/types/sdk/server`

- `isSafePublicUrl(url)` / `isPublicIp(address)`: the SSRF guard, as plain
  functions. Call the first on any URL a member typed before your server
  fetches it, clones it or resolves it: it accepts only public http(s), and
  refuses `localhost`, private and link-local ranges, CGNAT, `.local` /
  `.internal` suffixes, and every other protocol (a git `ext::` runs a command,
  a `file://` reads the server's disk). It does NOT resolve a hostname: DNS
  would change between the check and the connection anyway, so bound the
  address you finally connect to if that matters to you.
  `resolvesPublicly(host)` does resolve, and answers whether every address of
  the name reads as public (a name without any is refused).
  `safeFetchText(url, { maxBytes, timeoutMs, contentType?, accept?,
userAgent? })` is the one fetch built on them, for a small text body (a
  domain's proof, a calendar): the URL, its addresses and each redirect are
  checked again, three redirects at most, the body capped; every refusal
  throws a `NetRefused`, whose message is readable as is.
- `mapLimit(items, limit, fn)`: runs `fn` on every item, at most `limit` at
  once, results in the items' order. A pool, not waves: a slow item holds one
  slot only, so a background loop that probes many targets keeps its pace when
  a few of them hang until their timeout.
- `logFailure(logger, userSide, fields, msg, level?)`: logs a failure where
  its cause puts it. `warn` and `error` are the operator's ladder (a bug, the
  instance's configuration, one of its dependencies); a failure the user's own
  side explains goes out as `info` tagged `cause: 'user'`, still searchable.
  `isRemoteFailure(error)` says whether the far end is to blame (a name that
  does not resolve, a refused or silent connection, a bad certificate, a
  `NetRefused`); anything it does not recognise stays the instance's.
  `SdkLogger` is the structural subset of the app's logger: `debug`, `info`,
  `warn`, `error`, each `(obj, msg?)`.
- The device relay, for a service only a device can reach (a database on its
  loopback, a Dokploy on a LAN) through `agents.openTcp`: `relayDeviceOptions(ctx,
what)` (the workspace's devices, each with what keeps the caller from
  choosing it: `DeviceRelayOption[]`, the schema `deviceRelayOptionSchema` in
  `@deveye/types/sdk`), `authorizeRelayDevice(ctx, deviceId, what)` (the
  caller's `network` right on it; store `ctx.userId` as the author),
  `relayOf(agents, device, online, what)` (a `DeviceRelay`, after the offline
  and agent-version refusals), `relayForAuthor(deps, workspaceId, { deviceId,
authorUserId }, what)` (the same for a background job, the author's right
  re-checked; `SavedDeviceChoice` is that pair as a row stores it), and
  `openDeviceTunnel(relay, { host, port }, what)` (a `LocalTunnel` on
  `127.0.0.1` your driver or HTTP client connects to; close it in a
  `finally`), built on `localForwarder(connect, onClose?)`. `what` is the
  thing reached, in the messages (`'cette base'`). `DEVICE_NETWORK_RIGHT`
  (`'network'`) is the Devices permission that opens a machine's network to
  another feature; `DEVICE_ACCESS_DENIALS` spells out each `SdkAccessDenial`.
- Environment variables: `defineModuleEnv(spec)` (identity, for inference),
  `readModuleEnv(spec, source?)` (`{ values, defaulted }`),
  `moduleEnvProblem(spec)` (what the host refuses at boot, or `null`),
  `MODULE_ENV_NAME_PATTERN`; types `ModuleEnvSpec`, `ModuleEnvVar` (`int`,
  `text`, `path`, `url`, `flag`, `choice`, `secret`), `ModuleEnvValues`,
  `ModuleEnvDefault` (`{ name, reason: 'unset' | 'invalid', value }`). See
  [10-background-services](10-background-services.md#environment-variables-env).
- Domain names: `DOMAIN_HOST_PATTERN`, `normaliseDomainHost(raw)` (lowercase,
  port and trailing dots dropped: takes a raw `Host` header),
  `domainOwnershipRecord(featureId, host, token)` (the TXT record DevEye
  checks, `_deveye.<host>` holding `deveye-<slug>=<token>`), `SdkDnsRecord`.
- Visitors, pure functions that count people without recognising them:
  `parseUserAgent(ua)` (a `UserAgentInfo` `{ browser, os, device }`;
  `browser` and `os` are `null` when unrecognised, `device` is `'desktop'`,
  `'mobile'` or `'tablet'`), `looksLikeBot(ua)` (the robots that announce
  themselves), `visitorRef(salt, scope, ip, userAgent)` (a 16-character
  fingerprint from which neither the address nor the user agent comes back;
  change the salt daily, scope it per counter), `originHost(raw)` (the host of
  an origin, whatever form it came in, port dropped) and
  `normalizeReferrer(raw, ownHosts, maxLength)` (the referrer's host alone,
  `null` when empty or one of `ownHosts`). See
  [10-background-services](10-background-services.md#who-visits-depsgeo-and-the-visitor-helpers).
- `FeatureServer`: your `./server` export: `features`, optional `createRepo(q)`,
  `migrationsDir`, `dataSteps` (`FeatureDataStep[]`, each `{ id, atomic?,
run(ctx) }`: a rewrite of your rows that needs a key, run once at boot after
  the migrations and before any service, recorded by `id`; a step that throws
  stops the boot; `ctx` is a sessionless `FeatureDataStepContext` `{ q, repo,
cipherFor, keys, logger }` whose `cipherFor` throws when a workspace's key
  does not open; write it to run again from the top, or set `atomic` to have
  the step and its record commit together), `createService(deps)`, `mailSamples` (every email you send,
  on made-up data, for the administrator's mail tester: `SdkMailSample`
  `{ key, label, sender, build(ctx) }` where `ctx` is `{ origins, now }`;
  `sender: 'server'` builds an `SdkAccountMailMessage` and requires capability
  `'accounts.mail'`, `sender: 'workspace'` builds an `SdkWorkspaceMail`, what
  the Mail transport sends; build it with the SAME function as the real email,
  or the tester proves nothing), `e2e` (`FeatureE2eEntry`: `scenarios`, each an
  `SdkE2eScenario` `{ id, label, skip?, external?, moderator?,
passwordEncrypted?, steps }` run by
  an administrator against the live server with a throwaway account, and an
  optional `sweep()` that removes what a crashed run left OUTSIDE your tables,
  and an optional `isolation` (`FeatureIsolation` `{ sampleIds, seed, reads,
probes, items?, exempt?, lenient? }`: what an intruder from another
  workspace attempts, turned by the host into a two-account scenario; check it
  with `isolationProblems(features, isolation)`);
  `external` names the third party the scenario cannot pass without, which
  keeps it out of the server's unattended CI run, `moderator` opens the
  throwaway account as an instance moderator, and `passwordEncrypted` opens it
  encrypted by its password, so that the browser tier of its personal
  workspace seals under a key the server does not keep; a step receives an
  `SdkE2eContext` `{ account, send, fetch, waitFor, defer, state,
clientCipher, renewClientKey, repo, origins, signal }`, throws to fail, may
  return a detail and set `timeoutMs`;
  `clientCipher({ workspaceId? })` is the browser tier of your feature as the
  account's own device holds it, and `renewClientKey()` draws that account a
  new key, the previous one retiring (it needs `passwordEncrypted`);
  `fetch(path, init?)` is a sessionless request to the server's own listener,
  resolving `{ status, body, headers }`: header names lowercase, repeated
  values joined by `, `, and redirects not followed (a 302 comes back as is,
  its target in `headers.location`);
  register a `defer` right after creating anything that would survive the
  account's deletion), `accountExport` (a `FeatureAccountExport`: the fate
  of every table you own in the holder's data export, `store.omit`, `files`
  and the `account` / `workspace` hooks; see
  [13-account-export](13-account-export.md)), `sealed` (the
  `FeatureSealedColumn`s `{ table, column, id, match?, context? }` holding blobs
  of `keys.sealBytes`, each table one of `accountExport.tables`: the host
  re-wraps them when the server key changes; see
  [10-background-services](10-background-services.md#wrapping-key-material-of-your-own-depskeys)), `clientTier` (`{ cells }`, the
  `FeatureClientCell`s `{ table, column, label, key, workspace?, from?,
where? }` your client seals in the browser tier, each table one of
  `accountExport.tables`; see
  [04-storage-and-encryption](04-storage-and-encryption.md#the-browser-tier-what-the-server-only-stores)), `quotas` (one `FeatureQuotaEntry` per quota of the
  manifest, `perOperation` ones excepted, and none other: a `stock` gives
  `list(repo, ownerWorkspaceIds)`, the `SdkStockItem`s `{ id, workspaceId }` it
  counts, oldest first; a flow gives `count(repo, ownerWorkspaceIds)`; see
  [12-quotas-and-account](12-quotas-and-account.md)), `env` (the `ModuleEnvSpec` your
  variables are read with, `defineModuleEnv` / `readModuleEnv`: the host warns
  at boot about each one left to its default), `adminPending(ctx)` (what
  awaits a human decision, by id of `manifest.adminTabs`: the live badges of
  the moderators and administrators; cheap counts, asked again on every
  `live.pendingChanged()`), `adminFacts(ctx)` (your own figures for the
  overview of the administration popup, across every account: `SdkAdminFact`
  `{ label, value, unit: 'count' | 'bytes' }[]`); both get an
  `SdkAdminContext` `{ repo, pauses }`, sessionless (see
  [12-quotas-and-account](12-quotas-and-account.md#administration-tabs)),
  `externalServices(ctx)` (the
  external services you reach with the instance's own key, for the
  administrator's "Services externes" page: `SdkExternalService[]`, each
  `{ id, name, provider?, state, summary?, facts?, meters? }` with `state` one
  of `ok`, `degraded`, `down`, `inactive`; `ctx` is `{ repo, refresh }`;
  network calls are allowed, the host gives up after 8 s, so cache what is
  costly and skip the cache when `refresh` is set; never a service a
  workspace sets up itself), `domains` (`FeatureDomainsEntry`:
  `records(ctx, domain)`, `probe(ctx, domain)` returning `SdkDomainProbe`,
  optional `useCount(ctx, workspaceId)` and `onRemoved(ctx, domain)`, all given
  a sessionless `FeatureDomainsContext` `{ repo, origins, cipherFor, storeFor,
keys, dns, logger }` (`dns` is an `SdkDns`: `txt`, `mx`, `cname`); required
  with the manifest's `domains`, refused without), `items` (`FeatureItemsEntry`:
  `homeOf(repo, itemId, workspaceId)`, `labelOf(repo, cipher, itemId,
workspaceId)`, optional `shareable(repo, itemId, workspaceId)` answering
  `false` for an item its tier forbids to project, required by a `shareTier`
  other than `'never'`; optional `move` (`FeatureItemsMove`: `plan(ctx)`
  returning `SdkMovePlan` `{ blockers, drops, carries?, rows }` from a
  read-only `q`, the open `cipher` of the workspace the item lives in and your
  `keys`, and `apply(ctx)` given a TRANSACTIONAL `q`, your `repo` for reads
  only, the two workspaces' open ciphers and your `keys`) which lets an item change
  workspace. Omit `move` and your items simply cannot be moved, which is the
  safe default and a valid answer when an item depends on a workspace source
  that cannot follow it; optional `copy` (`FeatureItemsCopy`: `tree`, an
  `ItemTree`, plus optional `plan(ctx)` returning `SdkCopyPlan` `{ blockers,
drops, carries?, byClient? }` on the SOURCE, and `admit(ctx)` / `settle(ctx)` on the
  DESTINATION, inside the transaction, before and after the rows are written)
  which lets an item be copied to another workspace, of this DevEye or of
  another one; `byClient: true` says the server cannot read this item, sealed
  by the browser under a key of its own: no row is read and your client's
  `carryItem` copies it, and moves it, instead). A module with migrations also ships `src/server/migrations/`'
  destructive mirror `src/server/uninstall.sql` (`DROP TABLE IF EXISTS` on its
  own `ft_<slug>_` tables only; see 04-storage-and-encryption).
- `MovableCell` + `resealCells(q, cells, ownerId, ciphers)` +
  `countMovableCells(q, cells, ownerId)`: the two halves of a `move`. Declare
  one cell per encrypted column hanging off your item (`ownerScope` for a row
  that hangs off it indirectly, a literal subquery of yours taking the item id).
  `resealCells` reads and converts EVERYTHING before its first write and throws
  before writing anything if one cell resists: half a converted tree is
  unreadable forever and nothing can detect it, one encrypted blob being
  indistinguishable from another. The cell list is held BY HAND: revisit it
  whenever you add an encrypted column.
- `ItemTree` (`ItemTreeTable[]`, root first, every table before the ones that
  reference it): what an item is made of, the ONE hand-held list both gestures
  use. Per table: `table`, `idColumn` (absent on a pure link table), `idKind`
  (`'auto'` | `'uuid'`), `ownerColumn` / `ownerScope`, `sealed` (encrypted
  columns), `redact` (per sealed column, what travels instead of the clear
  text: a copy goes through the browser of a member who may only read the
  item, so no password or token ever travels; a secret in a column of its own
  goes in `omit`), `refs` (column to table of the tree, rewritten to the new ids),
  `workspaceColumn`, `userColumn` (rewritten to whoever copies), `omit` (left to
  the column default: a source of the origin workspace, a sync state), `cache`
  (rows the destination rebuilds: moved, never copied). On the root only:
  `orderColumn` (the copy lands last), `tier` `{ column, open, session?,
client? }` (the value the column holds for each tier an item can be in;
  `client` is the browser tier: the columns you declared in `clientTier` then
  travel sealed, and the browser of whoever copies opens and re-seals them on
  the way). On any table that names its `workspaceColumn`: `unique` `{ column, message }`
  (refused when the destination workspace already holds one: an item's name
  on the root, the listing of an app on a store on a child table).
  On any table of a tree without `tier`: `digests` (`ItemTreeDigest[]`, each
  `{ column, purpose, within, from, of }`): a column holding the keyed digest
  (`keys.ref`) of a value taken out of the sealed column `from` by
  `of(plain, row)` (`row` for what a plain column of the row adds to it),
  unique `within` the `'workspace'` or the `'item'`. A digest never travels:
  a copy lands with the destination's own, and a bundle that carries one is
  refused. `itemDigest(keys, digest, at, value)` is what your handlers call to
  write or look up the column; in a move, `itemDigestTaken(q, tree, itemId,
target)` tells `plan` whether the target already holds a `unique` digest of
  the item and `rekeyItemDigests(q, tree, itemId, target)` recomputes them in
  `apply`, after `resealCells`; `rekeyTreeDigests(q, tree, { cipherFor, keys })`
  rewrites every item of the tree, for a data step, and returns what it had
  to set aside (`unreadable`, `duplicates`: rows given a digest of their own)
  for the step to log.
  You never write the copy: `exportItemTree` / `importItemTree` are the host's
  business, with `itemTierOf` (which key seals the tree, an `ItemTier`:
  `'open'`, `'session'` or `'client'`), `countItemTreeRows` and the types
  `ItemTreeRow`, `ItemTreeRows`, `ItemTreeCells`, `ItemTreeDestination`. Derive your `move` cells with `movableCellsOf(tree)`.
  `itemTreeProblem(tree)` is what the host checks at boot. What is imported
  comes from a browser, possibly from another DevEye: the engine validates it
  against your tree, so keep the tree exact. `admit` receives the rows in the
  clear and may amend them (a globally unique key to regenerate) or throw (a
  quota: `ctx.quota.assert`, the destination owner's).
- `SdkFeatureDefinition` / `defineSdkFeature`: one command:
  `access?: { level?: 'read' | 'write'; extras?: string[]; item?: field |
SdkItemFinder; admin?: boolean; moderation?: boolean; scope?: 'account' }`
  (`item` names the targeted item, as an input field or as a function that
  finds it, and the host checks `level` and `extras` on it, override included;
  without it, the role decides; `admin: true` requires a global
  administrator on top of the feature check: fleet management, an admin-only
  administration tab; `moderation: true` a moderator or a global
  administrator, for the commands of a `moderation` administration tab;
  `scope: 'account'` runs the command
  in the caller's personal workspace whatever the client sent, for what acts on
  the account rather than on a workspace),
  `mutates?: boolean | readonly string[]` (`true` beats your feature's own
  topic, its id; a list names the topics to beat instead: your id, one of
  your `manifest.topics`, or another feature's topic whose screens mirror
  this data; an unknown topic is refused at boot), `handler(ctx, input)`.
- `SdkFeatureContext<Repo>`: see [03-server-handlers](03-server-handlers.md).
  Carries `isAdmin` (the caller is a global administrator: what a fleet-wide
  view keys on; a command that must require it declares `access: { admin:
true }`; `false` for a moderator), `progress(update: CommandProgress)` (`{
done?, total?, step? }`, pushed to the caller only, at most four frames a
  second, each one restarting its timeout), `transport: SdkSocketTransport`
  (capability `'agents'`; every method throws `forbidden` otherwise),
  `clientTier: SdkClientTier` (`assertFresh(blob)`: throws `validation`
  unless `blob` is a cell of the browser tier, `conflict` when it is sealed
  under a key that is no longer the workspace's current one, with the detail
  `staleKey` that `isStaleKeyRefusal(error)` recognises; call it on every
  cell a command receives; `current()`: `{ kid, held }`, the key the tier
  seals under in this workspace, `null` while there is none, and whether the
  server keeps a copy of it, for a feature that must refuse to call
  "end to end" what the server could open, or that draws keys of its own
  under the tier's),
  `secrecy: SdkSecrecy` (`isUnlocked()`; `isPasswordProtected()`: whether the
  session tier is really under the account's password, a personal workspace
  with password-based encryption on, to ask before an item may be called
  "protected"; `ticket(payload, { ttlSeconds?
})`: a short-lived ticket signed by the host
  and bound to the caller, their session, this workspace and your module, that
  a public route of your service redeems with `deps.secrecy.redeem`, two
  minutes by default; `redeem(ticket)`: the payload of a ticket THIS session
  minted, `null` for any other, for a gesture that must end where it began),
  `keys: SdkServerKeys` (the same object a service gets),
  `live: SdkContextLive` (`publish(event, payload)`: capability
  `'live.publish'`, the frame goes to the members of THIS workspace who hold
  `read` on your feature, and `event` must start with your feature id;
  `accountChanged(userId)`: the account's open clients, wherever they sit,
  re-fetch the account plan and your resources, and the host re-applies its
  `stock` limits; no payload, so no capability; `pendingChanged()`: what your
  `adminPending` counts may have moved, the host counts again, coalesced, and
  relights the badges of every moderator and administrator connected),
  `items: SdkItems`
  (`restrictions()`, `assert(itemId, level?)`, `canExtra(itemId, key)`,
  `forget(itemId)`, all on text ids: pass `String(row.id)` from a row-keyed
  table), `quota: SdkQuota` (below), `sharing: SdkSharing` (`scope()`
  returning an `SdkShareScope`: `foreignIds`, `homeOf`, `cipherFor`,
  `orderOf` (the rank a projected item holds in the active workspace), plus
  `setOrder(itemId, order)`) and `domains: SdkDomains` (`list()`, `get(id)`,
  `verified()` returning `SdkDomain` `{ id, workspaceId, host, token, verified,
verifiedAt, planPaused }` (`verified` is false while the owner's plan holds the
  name paused); throws `forbidden` unless the manifest declares `domains`),
  `providers: SdkProviders` (`get<T>(key)`: a published contract, whoever
  offers it; `undefined` when nobody does), `origins: SdkOrigins`
  (`{ app, public, site }`, where DevEye lives, as URLs without a trailing
  slash: `app` is the origin members use, `public` the one anyone reaches the
  public routes by, which differs when the host serves them on a domain of
  their own, the app itself possibly staying private, else the same; `site`
  the marketing site where the legal pages live, `null` when the host has
  none; for what a module hands to the outside world, an install snippet or a
  callback URL, never derived from the browser's location) and `net: SdkNet`
  (`fetch(url, init?)`: HTTP through the host's outbound guard, for any URL a
  member could have chosen. The URL, each redirect and the address actually
  connected to must be public, unless the instance opened its private network;
  a hop to another host drops `authorization`, `cookie` and `x-api-key`. A
  refused target rejects with a `NetRefused`, any HTTP status comes back as is.
  `init` is `{ method?, headers?, body?: string, signal?, redirect?: 'follow' |
'manual' }`, and the test harness takes a fake as `overrides.net`).
- `SdkQuota` (`ctx.quota`, `deps.quotaFor(workspaceId)`): the owner's plan
  against your `manifest.quotas`, the owner being the one of the workspace of
  the call. `limit(key)` (`null` unlimited; `0` while the host serves priority
  accounts first and the owner is not one), `assert(key, countAfter)` (throws
  `quota_exceeded` beyond the limit; `countAfter` is never called when
  unlimited), `usage(key)` (an `SdkQuotaUse` `{ used, limit }`, or `null`
  when unlimited; a `perOperation` key throws `validation`),
  `assertActive(key, itemId)` (throws `quota_exceeded` for a paused `stock`
  item run on demand), `paid()`, and the `SdkPlanPauses` reads,
  `isPaused(key, itemId)` and `paused(key)`, both synchronous. `SdkStockItem`
  `{ id, workspaceId }` is what a `stock` quota lists; `SdkPlanPauseChange`
  `{ key, paused, resumed }` is what `FeatureService.onPlanPause` receives.
- `FeatureStore`: `put/putJson/get/getJson/remove/keys`; `putJson`/`getJson`
  take a zod schema. `StorageEncryption = 'server' | 'session' | 'none'`.
- `SessionlessFeatureStore`: the service variant; `'session'` unrepresentable.
- `SdkCipher`: `encrypt`, `decrypt` (throws), `tryDecrypt` (null).
- `SdkQueryable`: `query<T>(sql, params): Promise<T[]>`,
  `execute(sql, params): Promise<{ affectedRows, insertId }>`.
- `DevEyeFacade`: `notify.hasRoute(itemId?)`, `notify.send(alert, { itemId?,
itemIds?, except? })` (an `SdkAlert`: `subject`, `body`, `payload?`, `embeds?`;
  `except` skips channel ids a live message already concluded on; `itemIds`
  delivers once to every channel routed to any of these items, for news that
  concerns several of them at a time),
  `notify.liveChannels({ itemId? })` (the routed `SdkLiveChannel`s able to
  carry a live message), `notify.postLive(channelId, message, messageId?)`
  (posts or edits an `SdkRichMessage` `{ content?, embeds? }`; resolves the
  id to keep for the next edit, `null` when the channel refused: stop there),
  `mail.listAccounts`, `members.list`, `workspaces.list` (capability
  `'workspaces.read'` and a global administrator as caller: every workspace,
  `{ id, name, kind, ownerUserId }`), `accounts.me()` (capability
  `'accounts.read'`: the caller's own `SdkAccount`, never someone else's),
  `usage.of(userId)` / `usage.ofMany(userIds)` (capability `'accounts.usage'`:
  an `SdkAccountUsage` `{ userId, quotas }`, `{ kind, used, paused }` by full
  key; `of` answers the caller's own or anyone's for a global administrator,
  `ofMany` is the administrator's alone), `devices.authorize/assertControl/list/isOnline`,
  `telemetry` (an `SdkTelemetry`: `snapshot(deviceId, ts)` returning an
  `SdkTelemetrySnapshot` or null, `pinInstant(deviceId, ts)`), `agents` (an
  `AgentsFacade`); each gated by the manifest's `nativeCapabilities`.
- Accounts: `SdkAccount` `{ id, email, username, isAdmin, canModerate, e2e,
suspended, created }` (`canModerate`: a moderator or a global
  administrator); `SdkAccounts` (`find`, `findByEmail`, `list(userIds)`,
  `search(query, limit?)`, `all()`), sessionless, for services;
  `SdkAccountUsage` `{ userId, quotas }` of `SdkAccountQuotaUse` `{ kind:
'stock' | 'flow' | 'perOperation', used, paused }`, `SdkUsage` (`of`,
  `ofMany`); `SdkAccountMail` (`configured`, `send(userId, message)`,
  `sendToModerators(message)`: one copy to each active moderator and
  administrator, never the reporter's address nor IP in it) over
  `SdkAccountMailMessage` `{ subject, paragraphs, notice?, button?,
footnote? }`. See
  [12-quotas-and-account](12-quotas-and-account.md#an-entry-in-the-user-menu).
- `SdkDevice`: `{ id, name, online, status, ownerUserId, workspaceId,
metricIntervalSeconds, effectiveMetricIntervalSeconds, report, deviceKey }`,
  what the devices facade reveals (`effectiveMetricIntervalSeconds` is the
  cadence the agent runs at: its own setting, or the default of its owner's
  plan; `deviceKey` is the X25519 public key the agent announced, base64, or
  `null` until it has: seal for it what only that machine may open).
- `FeatureService`: `start` (may be async; awaited at boot, before the agent
  sockets open), `stop`, `agentHooks?: FeatureAgentHooks`,
  `providers?: Readonly<Record<string, unknown>>` (keyed by a published
  provider key), `publicRoutes?(app: SdkPublicApp)` (capability
  `'routes.public'`; called once per listener the host exposes, register the
  same routes each time), `domainRoot?(req, reply, domain: SdkDomain)` (the
  page at `GET /` of one of your verified web domains; capability
  `'routes.public'` and `domains.web` required), `ownHosts?: readonly string[]`
  (names of the instance your feature serves whole, outside any customer,
  read from your env: each matches `DOMAIN_HOST_PATTERN`, differs from the
  app's and the public surface's hosts and is claimed by one feature only, or
  the boot refuses; reserved, no workspace can declare them and the domain
  proxy never routes them; requires `hostRequest`), `ownListener?: { port:
number }` (a listener of your own, opened by the host on this port, that
  serves your public routes and `hostRequest` for your `ownHosts` and your
  verified web domains, and nothing else; none of your routes stays on the
  other listeners, and the domain proxy sends your domains there; requires
  `ownHosts` and `hostRequest`; a port another listener holds is refused at
  boot), `hostRequest?(req:
SdkHostRequest, reply, domain: SdkDomain | null)` (every GET or HEAD no route
  matched, root included, on one of your `ownHosts`, `domain` then `null`, or
  on one of your verified web domains; your `publicRoutes` still win; behind
  the maintenance gate and rate-limited by the host; when several features
  verified the same name, the first installed that answers the path takes it;
  exclusive with `domainRoot`; capability `'routes.public'`, and
  `domains.web` when your manifest declares `domains`), `onPlanPause?(change)` (the
  `SdkPlanPauseChange` `{ key, paused, resumed }` of one of your `stock`
  quotas, once written: for what you hold open), `onAccountDeleted?(userId)`
  (an account is about to be deleted with everything it owns: end what you
  hold for it elsewhere; a throw aborts the deletion; may return an
  `SdkAccountDeletedNote` `{ paragraph }`, one sentence of yours in the
  confirmation email the holder receives), `health?()` (an
  `SdkServiceHealth` `{ state: 'up' | 'degraded' | 'down', reason? }` read by
  the public status page about once a minute: answer from memory, no network
  call nor write, 2 s at most; `reason` is shown publicly. Omit it when the
  process and the database are all you rely on).
- `SdkPublicApp`: `get(path, opts, handler)` / `post(path, opts, handler)`;
  paths are absolute (`/t.js`, `/api/t/b`) and a path the host already serves
  is refused at boot, `/` included: the root belongs to the host
  (`domainRoot`, `hostRequest`). `SdkPublicRouteOptions`: `rateLimit?: { max,
timeWindow }` (a per-address ceiling on top of the host's own),
  `exposure?: 'everywhere' | 'app'` (`'everywhere'`, the default, mounts the
  route on the app and the public surface; `'app'` on the app's own origin
  only, for a ticketed download or an OAuth callback), `rawBody?` (also hand
  the handler the undecoded body, JSON bodies only), `bodyLimit?` (the
  largest body accepted, in bytes; a megabyte by default).
  `SdkPublicHandler(req: SdkPublicRequest, reply: SdkPublicReply)`: the request
  is `{ headers, body (JSON, already decoded, `undefined` when absent or
unreadable), query? (the decoded query string), params? (the path
parameters), host? (the request's host as the host normalised it, untrusted),
rawBody? (on a route that asked for it), ip }`, nothing of a session;
  `body`, `query` and `params` are `unknown`, read them through a schema. The
  reply is the chainable `header(name, value)`, `code(status)`,
  `send(payload?)`. `SdkHostRequest`, what `hostRequest` receives, adds
  `method` (`'GET' | 'HEAD'`) and `path` (as received, still percent-encoded,
  without the query string: `/` at the root, `/promo` below it).
  `postStream(path, opts, handler)`: a POST whose body is never decoded nor
  buffered, for an uploaded file. `SdkPublicStreamRouteOptions`: `maxBytes`
  (required, enforced by the host, which cuts the connection past it),
  `exposure: 'app'` (required: never mounted on the public surface),
  `rateLimit?`. The request (`SdkPublicStreamRequest`) carries
  `body.contentLength` (`null` when chunked) and `body.bytes()`, an
  `AsyncIterable<Buffer>` consumable once; no path parameter, and the route is
  kept out of the CORS-widened paths, so authenticate it with a ticket.
- `FeatureServiceDeps<Repo>`: `repo`, `listWorkspaceIds`, `storeFor`,
  `cipherFor` (open tier), `deveyeFor` (notify only), `devicesFor` (`list`,
  `isOnline`), `membersFor` (`list`, capability `'members.read'`), `devices`
  (`SdkFleetDevices`: `find`, `isOnline`), `accounts` (`SdkAccounts`,
  capability `'accounts.read'`, `all()` included; `SdkAccount.e2e` marks a throwaway account of
  the end-to-end runner, never a person: check it, never the address;
  `suspended` an account an administrator suspended), `usage` (`SdkUsage`:
  `of`, `ofMany`, capability `'accounts.usage'`, no caller to check),
  `accountMail` (`SdkAccountMail`: `configured`,
  `send(userId, SdkAccountMailMessage)`, `sendToModerators(message)`, capability
  `'accounts.mail'`), `quotaFor(workspaceId)` (an `SdkQuota` for that
  workspace's owner, for what gets created outside any command), `pauses`
  (`SdkPlanPauses`: your paused `stock` items whatever the workspace),
  `telemetry`, `live` (`SdkLive`: `changed(workspaceId, topics?)`: your
  topic by default, or the topics named, your own secondary ones or another
  feature's; `publish(workspaceId, event, payload)`: capability
  `'live.publish'`, one frame to that workspace's connected readers;
  `accountChanged(userId)` and `pendingChanged()`, as on the context, the
  latter also from a public route), `audit` (system
  source, optional `userId`), `agents`, `access` (what a member may do NOW,
  without a session, for work that runs on their behalf: `feature(workspaceId,
userId, { level?, extras?, itemId? })` for your feature,
  `device(workspaceId, userId, deviceId, extras)` for the Devices permissions
  on one device, capability `'devices.read'`; an `SdkAccessVerdict`, `{ ok:
true }` or `{ ok: false, reason }`, read again on every call), `keys`,
  `objects(localDir)` (`SdkObjectStore`, capability `'objects'`: `kind`,
  `describe`, `put`, `putFile`, `get` with an inclusive `range`, `head`, `list`,
  `delete`, `deletePrefix`, `spoolDir`, `ephemeralRoot`; the host's disk under
  `localDir`, or its S3 bucket; seal with `sealStream`, read back with
  `openSealedStream` or `openSealedRange`, serve with `contentDisposition` and
  `parseByteRange`), `secrecy`
  (`redeem(ticket)`: an `SdkRedeemedTicket` `{ userId, workspaceId, payload,
cipher: { server, private } }`, the private cipher `null` while the caller's
  session is sealed; `null` as a whole for a ticket invalid, expired or minted
  by another module), `origins` (`{ app, public, site }`, as on the context),
  `domains` (`SdkFleetDomains`: `findByHost(host)` whatever the workspace, given
  the raw `Host` header, `get(workspaceId, id)`, `listVerified(workspaceId)`),
  `geo` (`SdkGeo`, capability `'geoip'`: `country(ip)`, the ISO 3166-1
  alpha-2 code from memory, `null` for a private or unknown address and while
  the database is not loaded; `attribution`, the `{ text, url }` credit to
  show wherever a country appears),
  `providers` (`SdkProviders`, same as on the context),
  `alertInstance({ key, level, title, detail? })` (`SdkInstanceAlert`: the
  instance's administrators on their `system` channels, for what the instance
  must fix; `level` is `info`, `resolved`, `error` or `critical`; one alert per
  key every ten minutes, nothing outside production),
  `tasks` (`SdkTasks`: `open({ userId, workspaceId, title, subject?, itemId?,
key?, cancel? })` returns an `SdkTask`, `id`, `progress(update)`,
  `done(note?)`, `fail(message, code?)`, `cancelled()`: the work a member
  launched and your service runs, shown in that account's operations area,
  see [10-background-services](10-background-services.md#work-a-member-launched-depstasks)),
  `createTicker({ intervalMs, tick })`, `logger`.
- `SdkServerKeys`: `sealBytes(plain: Uint8Array, context?: string): string`,
  `openBytes(sealed: string, context?: string): Uint8Array | null` (null:
  tampered, wrong context, or server keys changed; `context` binds the blob to
  its row, `<table>:<column>:<id>`, the same string both ways),
  `derive(salt, info, length): Uint8Array` (HKDF-SHA256 over the server key,
  never stored: for material that must survive the database),
  `ref(purpose, scope, value): string` (a keyed digest, HMAC-SHA256, 32 hex
  characters: for a column you find a row by without decrypting it; `purpose`
  names the use, `scope` is what the value is unique within, and the same
  value under two scopes gives unrelated digests; unchanged by a rotation of
  the server key). Server key, module-owned key material only, never user
  data; the host seals and digests under a sub-key of its own for each module.
- Sealed file container (`DEVB`): `sealStream(key, plain)` on the way into
  the object store, `openSealedStream` for the whole file, `openSealedRange`
  for an HTTP range (reads the header and the chunks that hold it only),
  `sealedSize(plainSize)` for the bytes it takes on the store; the chunk
  primitives `sealChunk`, `openChunk`, `openStreamDecipher`,
  `createBlobHeader`, `parseBlobHeader`, and the constants `BLOB_HEADER_LEN`,
  `BLOB_TAG_LEN`, `BLOB_CHUNK_BYTES`, `BLOB_CHUNK_SEALED`,
  `BLOB_VERSION_STREAM`, `BLOB_VERSION_CHUNKED`. See
  [04-storage-and-encryption](04-storage-and-encryption.md#files-the-object-store).
- Serving a file: `contentDisposition(filename, 'attachment' | 'inline')`
  (the header written safely for any name, the real one in the RFC 5987 form)
  and `parseByteRange(header, size)` (one `Range`: `{ start, end }` inclusive,
  `null` for a plain 200, `'unsatisfiable'` for a 416).
- A CSV for a spreadsheet: `toCsv(rows, separator?)` (byte order mark, CRLF, `;` by default) and `csvCell(value, separator?)`, which quotes what needs it and prefixes an apostrophe to a formula trigger (`=`, `+`, `-`, `@`) that is not a number, so a value that came from a form or a bank never evaluates.
- A name inside an export archive (`@deveye/types/sdk`): `safeSegment(name)`
  (one path segment safe on every file system), `safePath(path)` (segment by
  segment, never climbing) and `NameBook` (`take(path)` tells a second file of
  the same name apart, whatever the case). The host applies them to what you
  write; use them when you need to know the name beforehand.
- The holder's data export: `accountExportProblem(entry)` (what the host
  refuses at boot, or `null`; check it in your tests), `EXPORT_SECRET_COLUMN`
  (the column names that must be `omit` or `keep`), `exportTableRows`; types
  `FeatureAccountExport`, `SdkExportTable`, `SdkExportSkip`, `SdkExportFiles`,
  `SdkExportWriter`, `SdkAccountExportContext`, `SdkWorkspaceExportContext`
  (both contexts carry `leftToBrowser(count)`, for what your client writes
  instead). See [13-account-export](13-account-export.md).
- Reserved to native-id modules (capability `'agents'`): `AgentsFacade`
  (`isOnline`; the two orders a device's lifecycle gives the hub,
  `requestDestroy` (the agent uninstalls itself) and `disconnectAgent` (its
  socket closes now), each `false` when the agent is offline;
  `servedManifest()` (the manifest of the agent binaries the app serves, or
  null); `requestScan`, `pushConfig`; `metricIntervals(devices)` (the cadence
  each device's agent runs at); the ten sync orders `requestSyncConfig`,
  `requestSyncScan`, `requestSyncPush`, `requestSyncPushAck`,
  `requestSyncApplyChunk`, `requestSyncApplyStart`, `requestSyncApplyDir`,
  `requestSyncApplyLocal`, `requestSyncMove`, `requestSyncDelete`, each
  `false` when the agent is offline; `publishSyncProgress`,
  `publishSyncState`; the file orders of the explorer: `requestFilesMutate`,
  `requestFilesUpload`, `awaitFilesOp(opId, timeoutMs)`, `cancelFilesOp`;
  `dockerRun(deviceId, order, options?)` and `dockerInventory(deviceId,
timeoutMs?)`; `archiveFolder(deviceId, request, options?)` (an
  `AgentFolderArchive`, the `.tar.gz` of a folder pulled at the consumer's
  pace, its `summary` an `AgentFolderArchiveSummary` once ended;
  `AgentFolderArchiveRequest` is `{ path, exclusions, oneFileSystem }`);
  `openTcp(deviceId, { host, port })` (a connection the device opens on its
  side, as a `Duplex`); `buffered(deviceId)` for backpressure),
  `SdkSocketTransport` (`subscribeSync`, `unsubscribeSync`, `sendSyncChunk`
  returning the send-buffer size, `syncChunkBuffered`), `FeatureAgentHooks`
  (`onAgentConnect`, `onAgentOffline`, `onReport`, `onMetricsBatch`,
  `onIntegrity`, `onAuthEvents`, `onSyncChanged`, `onSyncIndex`,
  `onSyncChunk`, `onSyncAck`, `onSyncBusy`, `onSyncOpResult`,
  `onDeviceKeyChanged`, all optional). Their payload types come from
  `@deveye/types` itself, outside the SDK's stability promise.
- `FeatureError(code, message, details?)`: codes `validation`, `forbidden`,
  `not_found`, `conflict`, `locked`, `internal`.

## `@deveye/types/sdk/client`

- `FeatureClient`: your `./client` export: `Widget` (no props) and
  `Full({ closeFeature })`, both required unless `manifest.accountOnly`;
  `Art?` (the vignette of your card in the add market and on the About sheet:
  SVG children in the host's 160 x 90 frame, theme variables only; see
  [05-client](05-client.md#the-market-vignette-art)), `settingsPanels?` (one
  panel per manifest tab that needs one: `general`, `sources`, `sync`,
  `encryption`, custom ids), `TopbarWidget?` (no props: it may only show what
  your own commands return, which the server authorizes against the caller's
  grants; mounted inside a button that opens your feature, so nothing
  interactive in it), `AccountView?` (`manifest.accountEntry`;
  `AccountViewProps` `{ close, isAdmin, hint? }`), `AdminTabs?` (one
  component per id of `manifest.adminTabs`, no props, drawn under the header
  of the feature administration popup: no title, sticky header or scrolling
  container of its own), `cacheDurationMinutes?`, `preload?`, `holdSecrecy?`,
  `carryItem?` (`(ctx: ItemCarryContext) => Promise<string>`, the id of the
  copy: required by an item whose copy plan says `byClient`. `ItemCarryContext`
  is `{ itemId, to: { instanceId, workspaceId }, here, there, leave,
unlockedThere(run), signal, report(value) }`: `here` and `there` are
  `ClientCipher`s, `there` being `null` where the destination has no browser
  tier and the copy lands readable; `leave` asks you to remove the item here
  once it is written there; `unlockedThere` replays `run` after the
  destination's password prompt when it answers `locked`; `report` takes
  progress from 0 to 1),
  `accountExport?` (`(ctx: ClientAccountExportContext) => Promise<void>`: what
  only this browser can open, written to the archive the browser saves beside
  the server's. `ClientAccountExportContext` is `{ workspaces, includes(key),
unlocked(run) }`, each `ClientExportWorkspace` being `{ id, kind, opener(),
file(path, bytes, opts?) }`; see
  [13-account-export](13-account-export.md#what-only-the-browser-can-open)),
  `providers?` (named contracts offered to the host's screens, the ones
  published in [Client contracts](#client-contracts-sdkclientts)).
- `SettingsPanelProps`: `{ scope, canWrite, close, gone }`; `close()`
  dismisses the settings dialog and nothing more; `gone()` says the item
  being configured no longer exists here (deleted, moved), closes the
  dialog and makes the view that opened it leave the item; `SdkSettingsScope`
  is `{ kind: 'feature' }`, `{ kind: 'item', itemId, itemLabel }` or
  `{ kind: 'record', recordId, recordLabel }` (a row with its own sheet that is
  not an item, its tabs in `manifest.settings.record`). The item
  id is text, whatever key your table uses: a row-keyed feature reads it back
  with `Number(...)`. (`shareable: false`, which hides the Sharing tab for an
  item the server would refuse to project, is a field of the `scope` prop of
  the host's `FeatureSettingsButton`, below, not of the panel's scope.)
- `FeatureViewProps`: `{ closeFeature }`.
- `SdkTileSummary` `{ itemId, title, metrics, unavailable? }` and
  `SdkTileMetric` `{ key, label, value, tone? }`: what a linkable feature's
  `summarize` answers for a project's dashboard tile.
- `DevicesClientProvider` and `SdkDeviceSummary`: the Devices module's
  client contract (see `DEVICES_CLIENT_PROVIDER` above), and the other client
  contracts of the table above with their candidate rows.

## `@deveye/types/sdk/testing`

- `paperCell(plain, kid?)` and `readPaperCell(blob)`: a cell shaped like one of
  the browser tier, without any encryption, and what it holds. The harness's
  `clientTier.assertFresh` accepts key `overrides.clientKid` (default 1), which
  `clientTier.current()` answers with `held: overrides.clientKeyHeld`
  (default `false`).
- `createTestContext(overrides?)`: an in-memory `SdkFeatureContext` plus
  `recorded` (`notifications`, `liveMessages`, `audits`, `agentRequests`,
  `archiveRequests`, `pinnedInstants`, `livePublishes`, `accountChanges`,
  `cursorSeats`: the keys passed to `live.joinCursors` and whether each was
  `sealed`, `pendingChanges`: how many times `live.pendingChanged` was called),
  `forgotten` (the item ids passed to `items.forget`) and an inspectable
  `store.rows`. By default the caller is the owner, writes, is not an
  administrator, and sits in personal workspace 1 as user 1; the facade
  answers: `devices.authorize` resolves `testDevice({ id })` for an id nothing
  listed (active, online, unreported), `devices.list` is empty,
  `devices.isOnline` is true, `telemetry.snapshot` is null, `agents` records
  every request and answers true (file orders succeed, `dockerRun` succeeds,
  `dockerInventory` and `servedManifest` are null, `openTcp` rejects as for an
  offline device), `transport` is a no-op, `secrecy` is unlocked and `ticket`
  mints what the service harness's `redeem` reads back, `accounts.me()` is an
  account named after `userId`, `usage` follows the app's rule (the caller's
  own, anyone's for an administrator), `quota` is unlimited and `paid`,
  `keys.openBytes` answers `null` (unwrap in a service, where the harness
  keeps what it sealed), `items.restrictions()` is empty, `items.assert`
  applies the host's rule (an override replaces `canWrite`, both ways), `sharing.scope()` has no projection and the
  identity cipher, `domains` is empty, and `origins` is `https://deveye.test`
  / `https://public.deveye.test` / `https://site.deveye.test`. Overrides:
  `repo`, `userId`, `workspaceId`, `kind`, `isOwner`, `isAdmin` (a
  moderator is `isAdmin: false`), `canWrite`,
  `extras` (the grant as a role would carry it), `manifest` (its
  `extraPermissions`, so `canExtra` / `extraValue` follow the runtime rules;
  without it every extra answers `false` / `''`), `workspaces` (what
  `workspaces.list()` answers), `account` (what `accounts.me()` answers),
  `quotaLimits` (the plan's limits by your quota key; an absent key is
  unlimited), `paid`, `ownerWorkspaceIds` (handed to a quota counter),
  `quotas` (your server's `quotas`, what `quota.usage` counts through),
  `accountUsage` (what `usage` knows, by account), `pausedItems` (the items
  the plan holds paused, by `stock` key), `hasRoute`, `notifyAccepted` (what
  `notify.send` resolves; recorded either way), `liveChannels`, `devices`,
  `refuseDeviceExtras` (`devices.authorize` with `extras` throws `forbidden`,
  on every device or on the ids listed), `readOnlyDevices` (the same for
  `level: 'write'`), `dockerRun`, `dockerInventory`,
  `archives` (what `agents.archiveFolder` streams, by device id: `{ chunks,
summary? }` or an `Error`; a device without an entry throws), `openTcp`,
  `snapshots`, `deveye` (a partial facade), `unlocked` (false also seals the
  `'session'` cipher: `decrypt` throws `locked`, `tryDecrypt` answers null,
  like the app's session tier in a locked session), `itemRestrictions` (by
  item id), `itemExtras` (extra permissions overridden on one item, by item id
  then key: what `items.canExtra` answers there), `shares` (items projected
  into the workspace, as `itemId` to home workspace id), `domains` (every
  workspace mixed; `ctx.domains` answers for the active one), `origins`,
  `providers` (the contracts `ctx.providers.get` finds).
- `createTestServiceDeps(overrides?)`: the service twin, sessionless (no
  session cipher, no `'session'` row). `recorded` adds `tickers` (every
  `createTicker` call, so a test drives ticks by hand: `await
tickers[0].tick()`), `liveChanges` and `liveTopicChanges` (which topics a
  `live.changed(ws, [...])` beat) and `mails` (what `accountMail.send` and
  `sendToModerators` accepted, with the address; `sendToModerators` writes to
  the `accounts` given with `canModerate`), `instanceAlerts` (what
  `alertInstance` raised), `tasks` (every operation `tasks.open` opened, as
  `RecordedTask`: its opening, its `updates`, its `outcome`, `null` while it
  runs, and the `cancel` it gave, to play "Annuler"), and `stores` maps each
  workspace touched to its in-memory store. By default `access` grants every
  right, `accountMail` is configured and writes to the `accounts` given,
  `keys.sealBytes` answers a handle its `openBytes` opens (an unknown handle
  opens to `null`, like a tampered blob), `objects(localDir)` returns one
  `memoryObjectStore()` whatever the directory, and tickers never start on
  their own. Overrides: `repo`, `workspaceIds` (what `listWorkspaceIds`
  answers, `[1]` by default), `devices`, `members` (what
  `membersFor(workspaceId).list()` answers, by workspace id), `dockerRun`,
  `dockerInventory`, `archives`, `openTcp`, `access` (a partial
  `deps.access`), `accounts` (what `deps.accounts` knows and `accountMail`
  can write to), `mailConfigured`, `quotaLimits`, `paid`, `objects` (your own
  `SdkObjectStore`, to share one with your assertions), `quotas`,
  `accountUsage`, `pausedItems`, `hasRoute`, `notifyAccepted`, `liveChannels`,
  `origins`, `snapshots`, `countries` (what `geo.country` answers, by
  address; every address is unknown by default), `domains`, `providers`.
- `testDevice(over)`: an `SdkDevice` with sensible defaults (active, online,
  unreported, workspace 1, owner 1, the default cadence). `testDomain({ id,
host, ... })`: an `SdkDomain`, verified by default, for the `domains`
  override of both harnesses. `createTestDomainsContext({ repo?, dns?,
origins? })`: what the `domains` hooks receive, with lookups that find nothing
  unless `dns` says so. `memoryObjectStore({ kind?, spoolDir?,
ephemeralRoot? })`: a `MemoryObjectStore` with its `objects` exposed; `kind`
  is `'s3'` by default so a test exercises the remote path, the spool a real
  directory under the system's temporary folder.
- Types: `TestContext`, `TestContextOverrides`, `TestServiceDeps`,
  `TestServiceOverrides`, `RecordedCalls`, `RecordedServiceCalls`,
  `TestFeatureStore` (the store with its `rows`), `TestFolderArchive`,
  `MemoryObjectStore`.

## `deveye-sdk-client` (provided by the app)

The list below mirrors `@deveye/types/src/sdk/client-ambient.d.ts`, the typed
portrait of the barrel that DevEye's own CI checks against the real one; it is
maintained separately from the server sections above, and that file is the
authority when the two differ.

- UI kit: `Button` (`href` renders a real link with the button's look), `TextInput` (`onClear` puts a clear button in the field
  while it holds a value; touch screens only on a date field; `error` turns
  the field red and reads under it, `invalid` is the red border alone), `TextArea` (the
  same look over several lines; `autoGrow` makes the height follow the
  content, with no manual resize), `Checkbox`, `Switch`,
  `NumberInput` (the number field with its ± buttons: `value: number | null`,
  `min`, `max`, `step`, `live`), `Slider` (a labelled range input: `valueLabel` or `editable`,
  `marks`, `indicator`), `SearchSelect` (the dropdown: options
  (`SearchSelectOption`) carry `prefix` (any node), `detail`, `keywords`,
  `group` (a heading shared by the options of one category) and `disabled`
  (shown, not pickable); `placeholder` reads when no option matches the value;
  the search field appears from eight options on, or with `searchable`;
  `filters` adds a row of chips (`SearchSelectFilter`), `exclusive` ones
  acting as a radio; `resizeKey` opens a larger panel that grows by its
  corner, its size kept by the browser; `id` serves a label's `htmlFor`; with
  `multiple`, each option is a check box and `value` is an array), `SegmentedControl`,
  `ChoiceCards`, `SecurityTierChoice` (the two cards, open or protected, of an
  item whose module lets its tier be chosen: you write both descriptions;
  the protected one explains itself instead of being offered when the account
  has no password-based encryption, or for the reason you give in
  `unavailable`; `SecurityTier`, `SecurityTierChoiceProps`), `ActionMenu` (a "⋯" button that unfolds secondary actions
  above everything: `items` of `ActionMenuItem` `{ label, icon?, onSelect,
danger?, disabled?, detail? }`, `label`, an optional `trigger` in place of the
  dots; `ActionMenuProps`), `CopyButton` (copies `value`, confirms by its
  icon; `CopyButtonProps`), `Reveal` (a block that unfolds while `open` is
  true and folds back after, instead of popping), `LoadingVeil` (the veil of
  a re-read: a sibling of the scrolling area inside a positioned parent;
  `LoadingVeilProps`), `ProgressBar` (`value` from 0 to 1, or a sweep without
  it; `ProgressBarProps`),
  `LogOutput` (a raw log made readable: ANSI stripped, lines coloured by what
  they say, filter and copy; `LogOutputProps`), `CountBadge` (a counter pill:
  `count`, `tone`, `max`; `CountBadgeProps`), `SaveButton` (the save button
  of a settings panel, "Saving", "Saved", then its label again;
  `placement: 'footer'` by default pins it to the dialog's footer, `'inline'`
  leaves it where written), `Dialog`, `DialogCancelButton`, `Popup` /
  `OpenPopup` / `ClosePopup` (the imperative dialog layer), `openInfo`, `Term`
  (a glossary term that opens its definition; `GlossaryTermId` names the
  terms the glossary defines, `browserEncryption` and `deviceKey` among them),
  `PlainHttpNotice` (`{ className? }`: nothing, except on a page served over
  plain http, where it says what the browser tier loses and advises https), `StatusBadge`, `ConfirmDialog` (+
  `ConfirmRequest`), `FeatureSettingsButton` (`scope`, with `shareable?` on an
  item scope, `variant` (`'link'` renders an underlined word), `label`,
  `initialSection?`, `onOpenChange?`, `onGone?`: the item was deleted or moved
  from inside the settings, the detail view leaves it), `flashSettings(scope)`
  (points at the canonical settings button of `scope` for about a second, for
  a gesture taken outside the settings), `settingsStyles` (the canonical
  settings rows), `ReadOnlyNotice` (the one shape of a read-only refusal in a
  settings panel), `NotificationsNotice` (`scope`: the notice of a feature
  that declares no channel, or of an item that checks none, with the button
  to its Notifications tab, and a close button that hides it for that reader
  on that page; see
  [08-notifications](08-notifications.md#say-when-nothing-would-be-sent)), `ProviderKeys` + `ProviderKeyRow` (a fixed list of
  providers each wanting one key: the rows, the add/edit button and the
  dialog), `ErrorNote` (+ `ErrorNoteInput`, `ErrorNoteProps`: the banner of
  every failure shown, placed at the top of its view or dialog, with the
  caller's repair actions as children, an optional `onDismiss`, `inline` to
  keep it in its row, and a report button when the code is not one the user
  can act on; see [05-client](05-client.md#showing-a-failure)) and
  `openReport(context?)` (the report form, primed with what failed),
  `CountWidget` + `useWorkspaceCount` (+ `CountState`), `useDragReorder`,
  `UsageMeter` (a quota's gauge), `Dropzone`, `useFileDrop`, `pickFiles`,
  `filesOfDrop` (files picked or dropped, folders included, as `PickedFile`),
  `uploadFile` (an `UploadHandle`: `done`, `abort()`) + `UploadError`
  (`code` from the HTTP status, `aborted`),
  `saveFrom`, `Avatar` (a member's identity dot; `user` may be `undefined`),
  `userColorVar(color)` (the CSS variable of an account colour, the one the
  live presence paints with), `useColorScheme()` (`'dark'` or `'light'`, to
  re-read tokens from JS when the theme changes).
- `useDialogClose()`: the enclosing `Dialog`'s guarded close (unsaved-changes
  prompt included).
- `useDialogSubmit(fn | null)`: `fn` becomes the enclosing `Dialog`'s primary
  action (Enter triggers it); `null` clears it.
- `useDismissLayer(open, onEscape | null)`: registers the topmost dismissible
  layer while `open`, so Escape closes overlays innermost first; `null`
  absorbs Escape without closing.
- `useSubView(segment | null)`: names the screen shown inside your view
  (`'site'`, `'site/traffic'`) for the instance's usage figures and bug
  reports. Static segments only, never an id, a name or anything typed; counted
  while your view is the one open, the deepest screen mounted winning.
- Data: `useResource(key, load, fallback, deps?)` (its `error` is an
  `ErrorNoteInput`), `invalidate(...keys)`, `useResourceVersion(key)`,
  `onResourceChange(key, cb)`, `humanizeError(e, fallback)`,
  `errorNote(e, fallback)` (the note `ErrorNote` takes), `WsError` (the class a command rejects with:
  `code`, `message`, `details`; `instanceof` works), `featureApi(manifest)`
  (typed `send`, with an optional `{ timeoutMs }` for commands that query a
  slow third party, `{ onProgress }` for what the handler reports through
  `ctx.progress`, each update restarting the wait, and `{ workspaceId }` to run the command in another of the
  caller's workspaces, one of `useWorkspaces()`), `commandsApi(commands)` (the same over any list of
  contracts: `commandsApi(agentCommands)`, the agent transport, with
  `agentCommands` from `@deveye/types`).
- Long operations ([05-client](05-client.md#long-operations)):
  `runTask(options, run)` (`TaskOptions`: `feature`, `title`, `failed`,
  `itemId?`, `key?`, `subject?`, `description?`, `done?`, `dialog?`,
  `minimizable?`, `local?`, `cancel?`, `onDetach?`; `run` receives a
  `TaskContext`: `sendOptions` for the one command of the operation,
  `report({ value, step })` for work done in the tab, `raise()` to bring the
  dialog back before a prompt, `origin`, `id`), `useTaskRunner()` (the same
  function for a wait the screen draws itself: nothing shows while it is
  mounted, the area takes over if it unmounts), `useTasks({ feature, itemId?,
key? })` (the running operations of the active workspace, as `Task`),
  `TaskProgress` (the progress drawn in place; `TaskProgressProps`),
  `TaskError` (`code`: `closed`, `timeout`, `lost`, `conflict` or `cancelled`;
  its message is the sentence to show).
- HTTP, for the routes that serve binaries: `httpGet(path, schema)` (one replay
  after an access refresh), `httpFetch(path, init)` (the same, returning the raw
  `Response`), both routed to the instance of the active workspace;
  `APP_VERSION` (the DevEye version the interface was built from).
- The browser tier: `featureApi(manifest).clientCipher({ scope? })` (a
  `ClientCipher`: `seal(plain, label)`, `open(blob, label)`,
  `tryOpen(blob, label)`, `isLost(blob)` (sealed under a key that no longer
  exists: nothing will open it again), `protection`; opens the password prompt
  when the tab holds no key) and `.peekClientCipher({ scope?, reread? })`
  (never prompts, `null` instead; `reread` makes the tab read its keys again
  first, for a cell the cipher at hand did not open); `withClientKey(manifest, run, { scope? })` (calls `run(cipher)`,
  and once more with a fresh cipher when the server refused a cell because its
  key was renewed in the meantime: seal and send inside it);
  `newItemKey(cipher, label)` (`{ cell, cipher }`: a key of its own for one
  item, its cell to store in a declared column, and the `ItemCipher` that
  seals the parts of the item, a type of `@deveye/types/sdk/client`) and
  `openItemKey(cipher, label, cell)` (that cipher again, from the cell). For a feature
  whose manifest declares `clientTier: { memberKeys: true, renewalAdvice?,
covers? }`,
  which a shared workspace can then seal end to end (`renewalAdvice`: a French
  clause of 120 characters at most, without a capital or a full stop, shown
  after a key was renewed because a member who held it lost access: what to do
  about what that member already read; `covers`: a French plural noun phrase
  with its article, 60 characters at most, without a capital or a full stop,
  for a feature of which only a part goes through the tier, "les tableaux
  chiffrés": the settings then speak of that part and say the rest does not
  change, and you put `ClientKeyGate` where such an item opens, not over your
  whole view):
  `useClientKey(manifest, { scope? })` (`status`: `ready`,
  `locked`, `waiting` or `blocked`; `cipher`; `ensure()`), `ClientKeyGate`
  (`{ manifest, what, children }`: takes the place of your view while this
  account cannot open the key), `ClientProtectionNote`
  (`{ manifest, what, scope?, className? }`: the sentence saying who can read),
  `ClientKeyUnavailableError` (what `clientCipher()` rejects with while the key
  waits or is blocked; `status`).
  See
  [04-storage-and-encryption](04-storage-and-encryption.md#the-browser-tier-what-the-server-only-stores).
- Password-based encryption: `useSecrecy()` (live lock state), `withSecrecy(run)`
  (retry once after the unlock prompt on a `locked` error),
  `ensureSecrecyUnlocked()` (explicit unlock gesture), `touchSecrecy()` (keep
  the unlocked session alive during a long operation the user is watching),
  `useSecrecyHold(active)` (hold it unlocked while one screen needs it),
  `UnlockCancelledError` (the rejection of the two previous ones when the
  prompt is dismissed: a cancel, not a failure). Needed as soon as one of your
  commands reads `'session'` data.
- Live: `useLiveSegment`, `useLiveItemTarget`, `useLiveOutline(s)` (+
  `LiveOutlineProps`), `useTypers`, `useTypingSignal`.
- Push events: `onServerEvent(event, schema, cb)` (typed server-push
  subscription), `onSocketOpen(cb)` (the resubscribe-on-reconnect primitive),
  `isSocketOpen()`.
- Account and plan: `useAccountPlan()` (the account's `AccountPlan`, kept
  live; `null` while loading AND without a plan provider, never read it as
  "free"), `usePlanPauses()` (how many of the account's items its plan holds
  paused, by `<featureId>.<quotaKey>`), `PlanPausedBadge` (the badge of a
  paused item), `PlanPausedNotice` (`count`, `one`, `many`: the notice above
  a list that holds paused items), `openAccountView(featureId?, hint?)` (opens
  an account view, the given module's or the first one; `'pro'` preselects
  the paid offer), `openProOffer({ title?, body })` (the "available with the
  Pro offer" prompt, for a screen that knows the owner's plan leaves a feature
  out before sending anything), `useHiddenFeatures()`
  (the features in preview the current account does not see).
- Shared helpers: `formatBytesFr`, `DeviceFolderPicker` (`allowCreate: false`
  to pick only what exists), `DeviceFolderField` (a path on a device, typed or
  browsed; the label stays yours), `DeviceRelayField` (the device a service is
  reached through, fed by your command that returns `relayDeviceOptions`; a
  blocked device stays listed with its reason; the label and hint stay yours)
  and `useDeviceRelayOptions(load)` (its options, for a form that renders its
  own field), `PathExclusionsEditor` (the exclusions of a walked folder, as
  `PathExclusionItem` rows, validated with `pathExclusionProblem` from
  `@deveye/types`, the way the agent runs them), `DeviceKeyCheck`
  (`{ deviceId, className?, title?, fallback? }`: the fingerprint of a
  device's key, what this browser remembers of it, and the "I compared it on
  the machine" gesture; put it where you are about to seal something for a
  machine), `useDeviceKey(deviceId)` (the same as a `DeviceKeyView`:
  `key`, `fingerprint`, `status`, `confirm()`), `trustedDeviceKey(deviceId)`
  (the key to seal for, `null` without one, rejecting with `conflict` while a
  changed key is unconfirmed), `openAgentChannel(request)` (an encrypted
  channel to a device's agent under that key, as an `AgentChannel`:
  `send(bytes)`, `close()`; `request` is an `AgentChannelRequest`: `deviceId`,
  `kind`, `clear`, `payload?`, `open`, `onMessage`, `onClose`), `deviceFiles`
  (a device's files over such a channel: `list(deviceId, path)`,
  `analyze`, `search(deviceId, path, filter)`, `download(deviceId, path,
options?)` as a `Blob`, `put(deviceId, path, file, options?)`; `options`
  is a `TransferOptions`: `onProgress`, `signal`), `deviceLogs` (a device's
  logs over such a channel, nothing of a read in clear: `sources(deviceId,
options?)`, `query(deviceId, query, options?)` where `query` is a
  `DeviceLogQuery` and `options` a `LogReadOptions`: `signal`),
  `DeviceChannelNote`
  (`{ deviceId, className? }`: the discreet "encrypted all the way to the
  machine" mention for a screen that talks over a channel, with what this
  browser knows of the device's key), `useDevices()` (the
  workspace's devices through the Devices module's provider, `{ devices,
loading, error }`; empty, loaded and error-free without the module),
  `acquireMetrics(deviceId)` (a counted live metrics subscription; call the
  returned release), `joinPath(base, name)` and `isWinPath(p)` (device paths
  as the agent reports them), `safeHref(url)` (the `href` for a link whose
  address comes from data: http(s) and mailto only, `undefined` otherwise),
  `randomUuid()` (a v4 UUID, secure context or not), `copyText(value)` (writes
  to the clipboard and answers whether it worked), `PageLookFields` (the theme
  and accent of a public page you serve, your miniature under it; pairs with
  the page look exports of `@deveye/types/sdk`, see
  [11-cookbook](11-cookbook.md)).
- Rights and workspace: `useWorkspacePermissions()` (`isOwner`, `can`,
  `canFeature`, `canChannels`, `canManageItemGrants`, `canExtra` and
  `extraValue`; `canFeature` and `canExtra` take an `itemId` to answer for
  that item, override included), `useActiveWorkspace()` (`.kind`),
  `useWorkspaceMembers()` (the active workspace's members as the session
  lists them, empty before it answers), `useWorkspaces()` (the caller's
  workspaces on this instance, the active one included, with the features each
  has on), `useCurrentUser()` (the signed-in
  user, `null` before the session answers), `useFeatureLifecycle`,
  `useDomains(feature)` (`{ domains, loading, error }`, the feature's domains
  kept live, for a form that designates one).
- Composing another module: `moduleClientProvider<T>(key)` (the client
  contract another module offers under a key of `@deveye/types/sdk`,
  `undefined` when that module is not installed: degrade, never assume).
- Images: `fileToSquareDataUrl(file, { size, maxLength })` (a picked image
  resized to a square data URL under `maxLength` characters; throws a
  readable message), with `ACCEPTED_TYPES` and `MAX_INPUT_BYTES`, the
  inputs it accepts.
- Types: `InputChange` (the change event of a text input), `LiveSegmentKind`
  (`'view' | 'l1' | 'l2' | 'l3' | 'l4'`), `SecrecyState` (what `useSecrecy()`
  answers), `ConfirmRequest` (what a `ConfirmDialog` is opened with),
  `CountState` (what `useWorkspaceCount` answers), `ExternalResourceKey` (a
  resource key of an `x-` module), `LiveOutlineProps`, `PickedFile`,
  `UploadHandle`, `StickyHeaderProps`.
- Host navigation and frame: `openFeature(feature, itemId?)` (open another
  feature of the active workspace, on one of its items), `handFileTo(feature, file, purpose?)`
  and `useHandedFile(feature, cb)` (hand a `File` to another feature and open
  it; the recipient picks it up once, with `purpose` in its own terms;
  `HandedFile` is the parcel), `useRequestPopupWidth(px | null)`
  (ask the feature popup for a wider frame while mounted), `StickyHeader`
  (the top band of a view, its header and the tab bar under it, kept at the
  top while the content scrolls; `className` sets its layout; publishes its
  height as `--sticky-head` on its parent for a lower sticky band's `top`).

Anything not listed here is DevEye internal and may change without notice.
