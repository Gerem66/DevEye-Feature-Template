# Live presence

In a shared workspace, members see each other: who is in which view, cursors,
outlines on what someone else is looking at, and one-click teleport to a
peer's location. Most of it costs you nothing.

## What is free

- **Presence and cursors**: as soon as your feature is in the catalog, the
  presence widget shows "Alice · Counter" and cursors render over your view
  (a canvas of your own gives them its coordinates, see
  [A cursor surface of your own](#a-cursor-surface-of-your-own)).
- **Refresh on writes**: your `mutates` commands broadcast your topic; peers'
  clients re-fetch your resources. Covered in [05-client](05-client.md). A
  write that must not refresh everything beats one of your secondary topics
  instead (`manifest.topics`, `mutates: ['<topic>']`); see
  [02-manifest](02-manifest.md#secondary-topics-of-your-own).
- **Card outlines**: the home card of a feature a peer is inside gets their
  colored outline automatically.

## Declaring where you are (features with items)

Positions are paths of segments: `view:x-myfeature` then `l1`, `l2`, ... Your
view declares its depth so peers see "inside item 42", outlines land on the
right row, and teleport can reach it:

```tsx
// The open item declares l1; rows get outlines; teleport is consumed when ready.
useLiveItemTarget('l1', openedId === null ? null : `job:${openedId}`, listLoaded, (value) => {
    if (value === null) setOpenedId(null);
    else setOpenedId(parseId(value));       // ignore ids not in the list: the
                                            // target stays standing until ready
});

const outline = useLiveOutlines('l1');
... <div {...outline(`job:${row.id}`)}>    // peer-colored outline on that row
```

Two contracts to respect:

- **One declarer per level.** `useLiveSegment`/`useLiveItemTarget` declare the
  view's current position; call them once per kind, never per row. Rows use
  `useLiveOutlines`.
- **An item's segment is its bare id.** Declare `useLiveSegment('l1',
String(id))` for the open item, nothing else: `view:<your id>` already says
  what kind of item it is, and that bare id is how "open the settings of item
  42 from another workspace" and "join Alice" find your view.

## Writes without a command

Your `mutates: true` commands broadcast your topic on their own. A background
service writes without a command, so it says so itself:
`deps.live.changed(workspaceId)` makes every member's client re-fetch your
declared resources (and the workspaces linked by projections, for a
share-wired feature). Call it on state transitions, never on every tick: each
call re-fetches for everyone. `deps.live.changed(workspaceId, ['<topic>'])`
beats the topics named instead of your id: one of your secondary topics
(`manifest.topics`), or another feature's topic whose screens mirror what you
just wrote.

## Pushing your own frames (`live.publish`)

Invalidation says "something changed, ask again". Some state has to be seen AS
it changes: a cell someone just drew on a shared board, a token moved on a map.
Declare `'live.publish'` in `nativeCapabilities` and push the CHANGE itself:

```ts
// in a handler: the workspace is the caller's, already authorized
ctx.live.publish('x-myfeature.moved', { id, x, y });

// in a service, which has no caller: name the workspace
deps.live.publish(workspaceId, 'x-myfeature.moved', { id, x, y });
```

```tsx
// client side, while your view is mounted
useEffect(() => onServerEvent('x-myfeature.moved', movedSchema, apply), [apply]);
```

The frame reaches every member of that workspace connected right now and
holding `read` on your feature, and nobody else. `event` must start with your
feature id, like a command; it never carries a `requestId`, so it can never be
mistaken for a reply.

Three rules that come with the lane:

- **Push the change, never the state.** A full snapshot on every frame is what
  invalidation already does, more cheaply.
- **A frame can be missed** (a socket in backpressure drops it, a tab was
  asleep). Your client must be able to recover on its own (re-read your state
  on `onSocketOpen`, and on a frame that no longer makes sense) rather than
  assume every frame lands.
- **The rate is yours to hold.** Unlike `changed`, nothing throttles this lane:
  what bounds it is the cadence of the command that emits it.

When what moves is one of your **items** rather than the whole feature, a role
may hide it from some members of the room. Name the recipients instead, from a
service: `deps.live.publishTo(workspaceId, userIds, event, payload)` reaches
only the connections of those accounts, still among those holding `read`. A
live session on an item (several people editing one board) sends one frame per
room its participants sit in: that is also how an item shared into another
workspace reaches the people viewing it there, since the push lane does not
cross projections.

For what a client re-sends often without waiting for an answer (a selection,
a heartbeat), use `featureApi(manifest).post(name, input)` instead of `send`: no promise, no
timeout, no entry in the bug-report trace, dropped silently while the socket is
closed or backed up. The server still validates and authorizes it like any
command, and does not reply.

## A cursor surface of your own

DevEye's cursors are placed relative to the popup. Over a canvas that pans and
zooms, such a point means nothing to a peer looking elsewhere in the scene:
give DevEye your coordinates instead, and keep everything else (cadence,
glide, shapes, bubble, the account switch).

1. **Server**: when someone opens the item, after your own access check, seat
   their connection in your cursor channel: `await ctx.live.joinCursors(key)`
   (capability `'live.publish'`) resolves with `{ channel, connId }`, `null`
   outside a browser socket. Hand `channel` to the client; `connId` is the one
   the cursors of that participant carry. Call `ctx.live.leaveCursors(key)`
   when they leave. The channel gathers its participants whatever their
   workspace, so an item shared into another workspace works too.
2. **Client**: declare the surface with `useLiveCursorSurface(surface)`, where
   `surface` is `{ channel, fromScreen, toScreen, subscribe }`: client pixels
   to your coordinates and back, and a callback for when the mapping moves (a
   pan, a zoom). Pass a stable object. Only the view that is open counts.

Whatever else you draw from the peers' positions (a laser trail) comes from
`onLiveCursors(channel, cb)`.

### A sealed channel

Where the path of the pointer tells the content (a drawing your browser
encrypts: during a freehand stroke, the cursor is the stroke), seat the caller
with `ctx.live.joinCursors(key, { sealed: true })` and give the surface a
`codec`: `{ seal(plain), open(sealed, connId) }`, under a key the server does
not hold. Positions and the bubble's text then travel sealed, and the server
relays them without reading.

- DevEye hands `seal` a text of fixed length (96 characters for a position,
  842 for a bubble), sends the frames in the order of the gestures, and never
  sends in the clear while the surface has a codec. What `seal` returns holds
  in 512 characters for a position, 2048 for a bubble.
- It checks what `open` returns, and drops what does not open (`null`, or a
  rejection).
- Bind your seal to the sender's connection id: `joinCursors` returned the
  caller's, and `open` receives the one a frame claims to come from. Without
  it, the server could show one participant's position as another's.
- The server drops a position or a bubble that arrives in the clear in a
  sealed channel, and one that arrives sealed anywhere else. Give the same
  `sealed` to every caller of one channel.

The server still sees that a cursor moves and when, and the rhythm a bubble is
typed at.

A view that declares no surface keeps the popup's cursors, in the clear. Where
they would tell what the server must not read, switch them off with
`useLiveCursorsOff(active)` for as long as the screen is open: unless the view
declares a surface, nothing is sent, nothing is shown, and the bubble does not
open. The switch only removes the fallback to the popup: the sealed surface
you declare once the item's key is open keeps its cursors, and nothing leaves
in the clear in between.

## Typing indicator

For chat-like surfaces: `useTypingSignal().onInput()` while the user types,
`useTypers()` to render who else is. Location is never transmitted; declaring
your segment is what scopes it.
