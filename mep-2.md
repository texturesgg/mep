# MEP-2: Melee Game Status Protocol

- **Status:** Draft v0 (2026-12-03, synced to reference implementation; open for review)
- **Scope:** Local, read-only NDJSON status stream (discovery, framing, state topics, one-shot events, privacy rules, and clean-room conformance vectors).

## 1. Problem

OBS overlays, stream scoreboards, Discord Rich Presence clients, coaching tools,
and `start.gg` tournament auto-reporters currently inspect Melee by reading
emulator RAM, scraping window titles/stdout, or tailing partially written `.slp`
files. Every new native port or emulator update breaks those integrations.

`MEP-2` defines a small, client-agnostic, **read-only** local status stream
(modeled on OSC 7501). Any native port, Dolphin/Slippi bridge, or console
capture bridge emits it; every overlay, launcher, and tournament tool implements
it once.

Commands that control the game (`focus`, `quit`, `join_room`, `load_replay`) are
intentionally **out of scope** for `MEP-2` and belong in `MEP-3` (Session &
Scenario Handoff) with explicit authentication and trust boundaries.

## 2. Design Principles

- **Client-agnostic:** Zero client-, port-, or catalog-specific wire keys, env var names, or paths.
- **Strictly read-only:** Observers subscribe and receive status/events. The status server MUST ignore any incoming bytes or commands.
- **Never stall 60fps gameplay:** All outbound writes are non-blocking. If an observer falls behind, the host drops whole frames or disconnects that slow observer without blocking the simulation thread.
- **Observer-initiated discovery first:** Overlays and Discord RPC attach to an already-running game; they do not spawn it.
- **Privacy by default:** Auth tokens, sign-in URLs/codes, and private room codes/links are never exposed on the default status stream.

## 3. Transport and Discovery

### 3.1 Local Runtime Registry (Primary, Observer-Initiated)

Each running host publishes an instance descriptor file on startup and removes
it (and any socket file) on clean exit:
- **Linux:** `$XDG_RUNTIME_DIR/melee-status/<pid>.json` (fallback: `/tmp/melee-status-<uid>/<pid>.json`, directory mode `0700`)
- **macOS:** `$TMPDIR/melee-status/<pid>.json` (directory mode `0700`)
- **Windows:** `%LOCALAPPDATA%\melee-status\<pid>.json`

Descriptor JSON (compact or pretty UTF-8 JSON):
```json
{
  "v": 1,
  "instance_id": "9f2c8d1a-4b7e-4c11-9a2d-0123456789ab",
  "pid": 48120,
  "started_at_ms": 1796176800000,
  "host": { "name": "example-host", "version": "1.0.0" },
  "transport": {
    "unix": "/run/user/1000/melee-status/48120.sock"
  }
}
```

Supported `transport` keys (a host MUST provide at least one of `unix`, `tcp`, or `pipe`):
- `"unix"`: POSIX Unix domain stream socket path (primary on Linux & macOS; socket mode `0600`).
- `"tcp"`: Loopback-only TCP address `"127.0.0.1:<port>"` or `"[::1]:<port>"` (primary on Windows; optional anywhere). Observers MUST reject non-loopback TCP addresses.
- `"pipe"`: Optional Windows named pipe path (e.g. `\\.\pipe\melee-status-48120`).
- `"http_sse"` / `"ws"`: Optional loopback-only HTTP Server-Sent Events or WebSocket URLs (e.g. `"http://127.0.0.1:17501/events"`) for OBS Browser Sources. Hosts do not need to embed an HTTP server; a standalone bridge can serve these from any `MEP-2` host.

Observers handle stale descriptors by attempting connection and skipping unreachable entries (`ECONNREFUSED` / `ENOENT`).

### 3.2 Launcher-Initiated Push (Secondary)

When a parent launcher spawns a host and wants an immediate zero-discovery
connection before the game window opens, it MAY set:
```text
MELEE_STATUS_PUSH=127.0.0.1:<port>:<token>
```
The host connects outbound to loopback only and includes `"token"` in its
initial `hello` message. Hosts MUST reject non-loopback addresses and empty
tokens.

## 4. Wire Format and Lifecycle

- **Framing:** UTF-8 NDJSON — one compact JSON object terminated by a single `\n` (LF), **max 16,384 bytes (16 KiB)** per line (excluding `\n`). Writers MUST never emit embedded newlines or partial lines. Decoders MUST reject lines exceeding 16 KiB or invalid UTF-8.
- **Initial sync:** Immediately upon observer connection, the host sends `hello`, followed by the current `state` snapshot for every supported topic (`session`, `online`, `match`, `replay`).
- **Incremental updates:** Subsequent `state` messages are emitted only when that topic changes.
- **Throttling:**
  - **Structural changes** (activity change, online state change, match start/end, stock loss, pause toggle, stage/player/character/costume/team change) MUST emit immediately.
  - **Continuous numeric changes** (`percent`, `timer_secs`, replay `frame`) SHOULD coalesce to at most **4 Hz (250 ms)** so observers stay light.
- **Forward compatibility:** Observers MUST ignore unknown message `type`, unknown `topic`, unknown `event` names, and unknown fields inside objects.

## 5. Message Catalog

### 5.1 `hello` (Sent Once Per Connection)

```json
{
  "type": "hello",
  "v": 1,
  "instance_id": "9f2c8d1a-4b7e-4c11-9a2d-0123456789ab",
  "pid": 48120,
  "host": { "name": "example-host", "version": "1.0.0" },
  "caps": ["session", "online", "match", "replay", "events"]
}
```
- `v`: protocol major version (`1`).
- `token`: optional string, included ONLY on `MELEE_STATUS_PUSH` outbound connections.

### 5.2 `state` — Topic `session`

```json
{
  "type": "state",
  "topic": "session",
  "data": {
    "activity": "match",
    "profile": "competitive",
    "replay_path": null
  }
}
```
- `activity`: `"idle"` | `"menu"` | `"match"` | `"training"` | `"replay"` (extensible lowercase string).
- `profile`: optional human/machine label of active ruleset or mod set (or `null`).
- `replay_path`: active replay file path when `activity == "replay"`, else `null`.

### 5.3 `state` — Topic `online`

```json
{
  "type": "state",
  "topic": "online",
  "data": {
    "state": "searching",
    "queue": "Unranked",
    "search_ms": 4200,
    "players": [],
    "lobby": null,
    "reason": null
  }
}
```
- `state`: `"idle"` | `"connecting"` | `"searching"` | `"matched"` | `"lobby_waiting"` | `"lobby_playing"` | `"ended"` (extensible lowercase string).
- `lobby`: `null` when not in a room/lobby, or `{ "host": "...", "players": ["..."], "max": 4 }`.
- **Privacy & portability rule:** Private lobby codes, invite links, and sign-in tokens are intentionally excluded from MEP-2 (join mechanisms vary by port/friends system and exposing them on observer streams creates stream-sniping leaks).

### 5.4 `state` — Topic `match`

`data` is `null` whenever no match, training, or replay game is active.

```json
{
  "type": "state",
  "topic": "match",
  "data": {
    "stage": { "id": 31, "slug": "battlefield", "name": "Battlefield" },
    "match_kind": "stock",
    "timer_secs": 462,
    "time_limit_secs": 480,
    "teams": false,
    "paused": false,
    "frame": 1080,
    "players": [
      {
        "port": 1,
        "kind": "human",
        "character": { "id": 2, "slug": "fox" },
        "costume": 0,
        "stocks": 4,
        "percent": 34,
        "team": 0,
        "tag": "P1",
        "connect_code": null
      }
    ]
  }
}
```
- `stage.id`: canonical Melee stage ID (`stkind`), paired with stable lowercase `slug` and optional display `name`.
- `match_kind`: `"stock"` | `"time"` | `"coin"` (extensible string).
- `timer_secs`: remaining or elapsed seconds, or `null` when untimed.
- `time_limit_secs`: configured time limit in seconds, or `null` / `0` when untimed.
- `port`: 1-based (`1..=4`, extensible for >4 players).
- `kind`: `"human"` | `"cpu"` | `"demo"`.
- `character.id`: canonical Melee external CSS character ID (`CKIND_*`, matching `.slp`), paired with stable lowercase `slug` so overlays need no hardcoded ID table.
- `frame`, `tag`, `connect_code`: optional/nullable (omit or set `null` when unavailable).

### 5.5 `state` — Topic `replay`

`data` is `null` outside replay playback:
```json
{
  "type": "state",
  "topic": "replay",
  "data": {
    "path": "/path/to/game.slp",
    "frame": 1240,
    "total_frames": 5420,
    "paused": false,
    "takeover": false
  }
}
```

### 5.6 One-Shot `event` Messages

```json
{
  "type": "event",
  "name": "match_ended",
  "data": {
    "match": {
      "stage": { "id": 31, "slug": "battlefield", "name": "Battlefield" },
      "match_kind": "stock",
      "timer_secs": 310,
      "time_limit_secs": 480,
      "teams": false,
      "paused": false,
      "frame": 10200,
      "players": [
        { "port": 1, "kind": "human", "character": { "id": 2, "slug": "fox" }, "costume": 0, "stocks": 2, "percent": 68, "team": 0 },
        { "port": 2, "kind": "human", "character": { "id": 20, "slug": "falco" }, "costume": 1, "stocks": 0, "percent": 114, "team": 1 }
      ]
    },
    "winners": [1],
    "end_reason": "stocks"
  }
}
```
Standard event names:
- `match_ended`: carries final `match` snapshot (or `null`), `winners` (1-based winning ports; empty on draw/no-contest), and `end_reason` (`"stocks"` | `"time"` | `"lras"` | `"disconnect"` | `"unknown"`).
- `replay_saved`: `{ "path": "/path/to/game.slp" }`.
- `restarting`: `{}` (host is shutting down to re-exec; observers may keep watching the registry for the replacement PID).

### 5.7 Custom Extensions (`x.<vendor>.*`)

Core `MEP-2` topics and events stay small, universal, and strictly typed for features shared by two or more independent implementations. Vendor- or client-specific read-only state MAY share the same `MEP-2` stream using `x.<vendor>.*` namespacing (for example `topic: "x.example.ranked"` or `event` `name: "x.vendor.feature"`):

- Generic observers MUST ignore unknown `x.*` topics and events without error (preserving forward compatibility).
- Extensions MUST still obey `MEP-2` privacy rules: hosts MUST NOT emit secrets, auth tokens, OAuth/device sign-in URLs/codes, or private invite/room codes on public `MEP-2` streams (use authenticated `MEP-3` `event` frames instead).
- Proven `x.<vendor>.*` extensions may graduate into core `MEP-2` once adopted by two or more independent implementations.

## 6. Threat Model

- **Local-only access:** Sockets, named pipes, and registry files MUST be restricted to the current OS user (`0700` dir / `0600` socket on POSIX; current-user profile dir on Windows). Loopback TCP, HTTP SSE, and WebSocket listeners MUST bind `127.0.0.1` / `[::1]` only (never `0.0.0.0` or LAN interfaces), and observers MUST reject non-loopback `tcp` / `http_sse` / `ws` / `MELEE_STATUS_PUSH` addresses.
- **No secrets on the status bus:** Auth tokens, session cookies, OAuth/device sign-in URLs/codes, and unredacted private room invites MUST NOT be emitted on `MEP-2`.
- **No command injection:** `MEP-2` is strictly unidirectional (`host -> observer`). Hosts MUST ignore/drain any inbound bytes from observers.
- **DoS resilience:** Hosts MUST cap concurrent observer connections (recommended max: `16`) and use bounded per-client non-blocking outbound buffers so a hung or hostile local process cannot exhaust memory or drop game frames.

## 7. Clean-Room Conformance Test Vectors

Every compliant `MEP-2` parser MUST accept the following single-line NDJSON frames and preserve forward compatibility on unknown fields/types:

1. **`hello`:**
   ```json
   {"type":"hello","v":1,"instance_id":"9f2c8d1a-4b7e-4c11-9a2d-0123456789ab","pid":48120,"host":{"name":"example-host","version":"1.0.0"},"caps":["session","online","match","replay","events"]}
   ```
2. **`state` (`session`):**
   ```json
   {"type":"state","topic":"session","data":{"activity":"match","profile":"competitive","replay_path":null}}
   ```
3. **`state` (`match` active):**
   ```json
   {"type":"state","topic":"match","data":{"stage":{"id":31,"slug":"battlefield","name":"Battlefield"},"match_kind":"stock","timer_secs":462,"time_limit_secs":480,"teams":false,"paused":false,"frame":1080,"players":[{"port":1,"kind":"human","character":{"id":2,"slug":"fox"},"costume":0,"stocks":4,"percent":34,"team":0,"tag":"P1","connect_code":null}]}}
   ```
4. **`state` (`match` cleared):**
   ```json
   {"type":"state","topic":"match","data":null}
   ```
5. **`event` (`match_ended`):**
   ```json
   {"type":"event","name":"match_ended","data":{"match":null,"winners":[1],"end_reason":"stocks"}}
   ```
6. **Forward compatibility (MUST parse as unknown without error):**
   ```json
   {"type":"state","topic":"future_topic","data":{"x":1},"extra_field":true}
   ```
   ```json
   {"type":"future_message","v":1}
   ```
7. **Rejection cases (MUST fail closed):**
   - Any line exceeding **16,384 bytes** (16 KiB).
   - Non-loopback `tcp` address in a descriptor (e.g. `"tcp": "192.168.1.50:9000"`) or `MELEE_STATUS_PUSH`.
   - `hello` with unsupported protocol version (`v != 1`).

## 8. Open Questions for Peer Review

1. **Character/stage ID convention:** Confirm external CSS IDs (`CKIND_*`, matching `.slp`) paired with lowercase `slug` strings fit Dolphin/Slippi overlays and native ports cleanly.
2. **OBS Browser Source ergonomics:** Keep hosts socket/TCP-only and rely on a tiny shared localhost SSE/WS bridge (`melee-status obs`), or also specify optional direct host SSE/WS?
3. **Dolphin / Slippi bridge:** Confirm which fields a thin `.slp`-tailing / Dolphin bridge can populate reliably (`match` + `match_ended` + `replay_saved`, with `online` optional via `caps`).
4. **Set score metadata:** Keep `match` strictly per-game (leaving set score / sponsor tags to overlays & tournament tools), or include an optional `set` object when the host knows it?
