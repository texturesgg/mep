# MEP-3: Session & Scenario Handoff

- **Status:** Draft v0 (2026-12-03, synced to reference implementation; open for review)
- **Scope:** Local-only, authenticated, capability-gated NDJSON control, private session notifications (`event`), and scenario handoff protocol (`focus`, `quit`, `load_replay` / `replay@frame` + takeover, `load_savestate`, `start_match`, `join_room`, `set_online`, `resume` tokens, and clean-room conformance test vectors).

## 1. Problem

Launching or steering a *Super Smash Bros. Melee* host into a networked room,
local match, replay timestamp (`replay@frame` with optional live takeover), or
training savestate currently relies on client-specific CLI flags, OS URI
schemes, or ad-hoc IPC protocols. Launchers, replay viewers, coaching tools, and
tournament runners must maintain separate adapters for every emulator and native
decomp port.

`MEP-3` defines a small, client-agnostic, **trust-gated local control and
handoff protocol** (complementing read-only `MEP-2` and modeled on OSC 7577 for
capability checks and resume tokens). Any launcher, tournament runner, replay
browser, or coaching tool speaks `MEP-3` once; any compliant host accepts it
under its own security policy.

Public read-only game telemetry (`session`, `online`, `match`, `replay`, one-shot
events) is intentionally **out of scope** for `MEP-3` and belongs in `MEP-2`
(Melee Game Status Protocol). By contrast, sensitive launcher-only notifications
(private invite/room codes, device sign-in codes/URLs, planned `restarting`
handoff notices) MUST NOT be broadcast on public `MEP-2` and instead use
authenticated `MEP-3` `event` frames.

## 2. Design Principles

- **Client-agnostic:** Zero client-, port-, emulator-, or catalog-specific wire keys, env var names, or paths.
- **Strictly local-only:** Transport is restricted to POSIX Unix domain sockets (`0600` in a `0700` directory) or loopback-only TCP (`127.0.0.1` / `[::1]`). Non-loopback endpoints MUST be rejected.
- **Authenticated by default:** Unlike read-only `MEP-2`, `MEP-3` executes host actions. Every session is protected by an ephemeral 32-byte random bearer token (64 lowercase hex characters), verified using constant-time comparison before any command is accepted.
- **Fail-closed on capabilities (`need`):** Every command declares required capability keys in `need`. Hosts MUST reject any command requiring an unknown or unsupported capability with `code: "unsupported_need"` without side effects.
- **Receiver-owned trust:** Hosts retain all security decisions. Hosts validate local filesystem paths, enforce their own allowlists or confirmation prompts for remote endpoints (`join_room`) or destructive actions (`quit`), and always reply with a structured `ack`.
- **Never stall 60fps gameplay:** Host-side polling and `ack` emission are strictly non-blocking so IPC traffic cannot drop game frames.

## 3. Transport, Discovery, and Authentication

### 3.1 Ephemeral Session Token

Each `MEP-3` handoff session uses a fresh, per-session bearer token:

- Generators MUST sample **32 cryptographically secure random bytes** from the OS CSPRNG and encode them as **64 lowercase hexadecimal characters** (`[0-9a-f]{64}`).
- Receivers MUST validate tokens with a **constant-time byte comparison** and reject empty tokens or tokens containing whitespace or control characters.
- Tokens MUST NEVER be passed on command-line arguments (`argv` is exposed via `/proc/<pid>/cmdline` and process listings), MUST NEVER be emitted on `MEP-2`, and SHOULD NOT be written to world-readable logs.

### 3.2 Launcher-Initiated Handoff (`MEP3_HANDOFF` — Primary)

When a parent launcher, replay viewer, or tournament runner spawns a host and
wants immediate control without registry discovery, it binds a local endpoint,
generates an ephemeral 32-byte hex token, and passes both via the
`MEP3_HANDOFF` environment variable:

```text
MEP3_HANDOFF=unix:///run/user/1000/melee-handoff/ctrl-48120.sock#<64-hex-token>
MEP3_HANDOFF=tcp://127.0.0.1:45123#<64-hex-token>
MEP3_HANDOFF=tcp://[::1]:45123#<64-hex-token>
```

For concise loopback TCP tooling, parsers MAY also accept the shorthand form
`127.0.0.1:<port>:<token>` or `[::1]:<port>:<token>` as equivalent to
`tcp://<loopback>:<port>#<token>`.

Connection rules:
- **Unix sockets:** Path MUST be absolute, and the socket file MUST have mode `0600` inside a `0700` directory.
- **TCP:** Host MUST be loopback (`127.0.0.0/8` or `::1`) with a non-zero port. Peers MUST reject `0.0.0.0`, LAN IPs, hostnames, or port `0`.
- Upon connecting, the host sends its `hello` message containing `token`, `client`, `capabilities`, and optional `pid`. The controller verifies `token` in constant time and sends its own `hello` back before dispatching `command` messages.

### 3.3 Local Runtime Descriptor (Secondary, Attach-to-Running-Host)

A running host that opts in to local control MAY listen on a private endpoint
and write a `0600` descriptor file inside a `0700` per-user directory:
- **Linux:** `$XDG_RUNTIME_DIR/melee-handoff/<pid>.json` (fallback: `/tmp/melee-handoff-<uid>/<pid>.json`, directory mode `0700`, file mode `0600`)
- **macOS:** `$TMPDIR/melee-handoff/<pid>.json` (directory mode `0700`, file mode `0600`)
- **Windows:** `%LOCALAPPDATA%\melee-handoff\<pid>.json`

Descriptor JSON:
```json
{
  "schema": "mep.handoff/1",
  "protocol_version": 1,
  "pid": 48120,
  "started_at_ms": 1796263200000,
  "client": { "name": "example-host", "version": "1.0.0" },
  "capabilities": ["focus", "quit", "load_replay", "replay_takeover", "load_savestate", "start_match", "join_room", "resume"],
  "transport": {
    "unix": "/run/user/1000/melee-handoff/48120.sock"
  },
  "token": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
}
```

Supported `transport` keys (at least one of `unix` or `tcp` MUST be present):
- `"unix"`: POSIX Unix domain stream socket path (mode `0600`).
- `"tcp"`: Loopback-only TCP address (`"127.0.0.1:<port>"` or `"[::1]:<port>"`). Controllers MUST reject non-loopback addresses.

Hosts MUST remove their descriptor file and socket file on clean exit. Controllers skip unreachable/stale descriptors (`ECONNREFUSED` / `ENOENT`).

## 4. Wire Format and Lifecycle

- **Framing:** UTF-8 NDJSON — one compact JSON object terminated by a single `\n` (LF), **max 16,384 bytes (16 KiB)** per line (excluding `\n`), matching `MEP-2`. Writers MUST NOT emit raw newlines or embedded NUL (`\u0000`) bytes. Decoders MUST reject lines exceeding 16 KiB, invalid UTF-8, or embedded NUL bytes.
- **Versioned envelope:** Every `MEP-3` v1 frame MUST include `"schema": "mep.handoff/1"` and `"type": "hello" | "command" | "ack" | "event"`. Decoders MUST fail closed on missing or unrecognized `schema` values.
- **Mandatory mutual `hello` handshake:**
  1. Each peer MUST send `hello` as its first frame with `"protocol_version": 1`, `"token"`, `"client"`, `"capabilities"`, and optional `"pid"` (`u32`, omitted when unavailable).
  2. In host-listening mode (Section 3.3), the connecting controller sends `hello` first and the host verifies `token` before replying with its own `hello`, ensuring the host never discloses its bearer token to unauthenticated local probes.
  3. The receiving peer MUST verify `protocol_version == 1` and verify `token` in constant time.
  4. If a controller sends a `hello` with an invalid token, or sends a `command` before completing an authenticated `hello`, the host MUST reply with an `ack` having `ok: false, code: "unauthorized"` and close the connection.
- **Command correlation & fail-closed `need` gating:**
  1. Every `command` carries a non-empty correlation `id` string (max 128 bytes, no control characters), a `need` array of required capability keys (default `[]`), and an `action` object.
  2. Before executing `action`, the host MUST verify that EVERY key in `need` is present in the host's supported `capabilities` set. If any key is unsupported or unknown, the host MUST NOT execute `action` and MUST reply with `ack { "ok": false, "code": "unsupported_need" }`.
  3. Decoders MUST preserve unknown `action.kind` values during parsing so hosts can inspect `need` first and return a structured `unsupported_need` acknowledgement instead of dropping the connection.
  4. Every validated command MUST receive an `ack` carrying the same correlation `id`.
- **Resume tokens:** A host MAY include an opaque `resume_token` string (max 1,024 bytes) in a successful `ack` (for example after `join_room`, `start_match`, or before a planned profile switch / restart). A controller can later send a `resume` action with that token to restore the session. Resume tokens are host-issued and opaque; controllers MUST NOT parse them, and hosts MUST reject expired, unrecognized, or tampered tokens with `not_found` or `rejected`.
- **Private host-to-controller `event` notifications:** After mutual authentication completes, a host MAY emit one-way `event` frames (`type: "event"`) to authenticated controllers for private launcher-only session updates (such as private invite/room codes, device sign-in codes/URLs, or `restarting` handoff notices). Hosts MUST NEVER send `event` frames to unauthenticated peers. Because `event` frames are asynchronous, controllers MUST tolerate `event` frames arriving interleaved before a pending command's `ack`.

## 5. Message Catalog

### 5.1 `hello` (Host <-> Controller Handshake)

```json
{
  "schema": "mep.handoff/1",
  "type": "hello",
  "protocol_version": 1,
  "token": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
  "client": { "name": "example-host", "version": "1.0.0" },
  "capabilities": [
    "focus",
    "quit",
    "load_replay",
    "replay_takeover",
    "load_savestate",
    "start_match",
    "join_room",
    "resume",
    "set_online"
  ],
  "pid": 48120
}
```

Optional field:
- `pid` (optional `u32`, omitted when absent): OS process ID of the sending peer. Outbound `MEP3_HANDOFF` hosts SHOULD include `pid` so parent launchers can correlate the authenticated handoff stream with the spawned host process.

Standard capability keys (extensible lowercase strings; vendor/client extensions SHOULD use `x.<vendor>.*` namespacing — see Section 5.5):
- `"focus"` — bring the host window to the foreground.
- `"quit"` — request graceful host shutdown.
- `"load_replay"` — load a local replay file (`.slp` or host-supported format), optionally seeking to `start_frame`.
- `"replay_takeover"` — enable live player takeover from a replay at `takeover_frame` on `takeover_port`.
- `"load_savestate"` — load a local training/scenario savestate file.
- `"start_match"` — launch directly into a local match with `stage`, `players`, and `rules`.
- `"join_room"` — join or host a networked room/lobby (`room_id`, `role`, optional `endpoint`).
- `"resume"` — restore a session or scenario from a host-issued `resume_token`.
- `"set_online"` — optional online queue/session state transition (e.g., `"searching"`, `"idle"`, `"leave_room"`, `"leave_match"`).

### 5.2 `command` (Controller -> Host)

Envelope:
```json
{
  "schema": "mep.handoff/1",
  "type": "command",
  "id": "cmd-1",
  "need": ["load_replay", "replay_takeover"],
  "action": {
    "kind": "load_replay",
    "path": "/replays/battlefield-g1.slp",
    "start_frame": 1200,
    "takeover_frame": 1320,
    "takeover_port": 1
  }
}
```

Standard `action` variants (tagged by `"kind"`):

1. **`focus`** (`need`: `["focus"]`):
   ```json
   { "kind": "focus" }
   ```
2. **`quit`** (`need`: `["quit"]`):
   ```json
   { "kind": "quit" }
   ```
3. **`load_replay`** (`need`: `["load_replay"]`, plus `"replay_takeover"` when takeover fields are set):
   - `path` (string, required): local replay file path.
   - `start_frame` (optional `i32`): frame index to seek to on load (`replay@frame`).
   - `takeover_frame` (optional `i32`): frame index at which live takeover begins.
   - `takeover_port` (optional `u8`, `1..=8`): 1-based player port controlled by the user during takeover.
4. **`load_savestate`** (`need`: `["load_savestate"]`):
   - `path` (string, required): local savestate file path.
5. **`start_match`** (`need`: `["start_match"]`):
   - `stage` (object, required): `{ "id": 31, "slug": "battlefield" }` — canonical Melee `stkind` (`id`) and/or stable lowercase `slug` (at least one MUST be provided).
   - `players` (non-empty array, required): each entry has `port` (`1..=8`, unique), `kind` (`"human"` | `"cpu"` | `"demo"`), `character_id` (optional `u16`, canonical `CKIND_*`) and/or `character_slug` (optional string; at least one required), plus optional `costume` (`u8`), `team` (`u8`), `cpu_level` (`u8`), `tag` (string).
   - `rules` (object, required): `match_kind` (`"stock"` | `"time"` | `"coin"`), optional `stocks` (`u8`), optional `time_limit_secs` (`u32`), `teams` (`bool`), optional `pause` (`bool`).
6. **`join_room`** (`need`: `["join_room"]`):
   - `room_id` (string, required): opaque room/lobby identifier or join code.
   - `role` (string, optional, default `"player"`): `"player"` | `"spectator"` | `"host"`.
   - `endpoint` (optional string): signaling or relay endpoint URL. Treated as untrusted input; hosts MUST enforce their own allowlist or user trust prompt before connecting.
7. **`resume`** (`need`: `["resume"]`):
   - `resume_token` (string, required): opaque token previously returned in a host `ack`.
8. **`set_online`** (optional, `need`: `["set_online"]`):
   - `state` (string, required): desired online transition (`"searching"`, `"idle"`, `"leave_room"`, `"leave_match"`, extensible lowercase string).
   - `queue` (optional string): queue/mode label when entering search (e.g. `"unranked"`, `"ranked"`).

### 5.3 `ack` (Host -> Controller)

```json
{
  "schema": "mep.handoff/1",
  "type": "ack",
  "id": "cmd-1",
  "ok": true,
  "code": "ok",
  "message": "replay loaded",
  "resume_token": "rt_0194f2a8c9d0"
}
```

Standard `code` values:
- `"ok"` — command accepted/executed (`ok` MUST be `true`).
- `"unauthorized"` — missing/invalid bearer token or command sent prior to authenticated `hello`.
- `"unsupported_need"` — one or more capability keys in `need` (or the `action.kind`) are not supported by this host.
- `"busy"` — host cannot perform the transition right now (e.g. active match lock, pending trust dialog, or full command queue).
- `"invalid_argument"` — malformed or out-of-range parameters (empty path, invalid port, missing stage/character identifier).
- `"not_found"` — referenced replay file, savestate, stage, character, room, or `resume_token` does not exist.
- `"rejected"` — host security policy or user confirmation declined the action.
- `"internal"` — unexpected internal host failure.

Invariant: `ok == true` if and only if `code == "ok"`. Decoders MUST reject inconsistent `ack` frames (such as `ok: true` with `code: "rejected"`).

### 5.4 `event` (Host -> Authenticated Controller)

One-way host-to-controller notifications for private launcher-only session updates that MUST NOT be broadcast on public `MEP-2` streams:

```json
{
  "schema": "mep.handoff/1",
  "type": "event",
  "event": "restarting",
  "data": { "resume_token": "rt_0194f2a8c9d0" }
}
```

Fields:
- `event` (string, required): non-empty printable non-whitespace ASCII event kind (`0x21..=0x7E`, max 128 bytes). Well-known examples include private invite/room code updates (e.g. `"room_invite"`), interactive device sign-in prompts (e.g. `"device_auth"` with verification code/URL), and `"restarting"` handoff notices. Vendor/client-specific event kinds SHOULD use `x.<vendor>.*` namespacing (see Section 5.5).
- `data` (JSON value, optional, default `{}`): structured payload associated with the event.

Hosts MUST ONLY emit `event` frames to controllers that have completed the authenticated `hello` handshake. Controllers MUST tolerate `event` frames arriving asynchronously, including interleaved while waiting for a command `ack`.

### 5.5 Custom Extensions (`x.<vendor>.*`)

Core `MEP-3` capabilities, actions, and events stay small, universal, and strictly typed for features shared by two or more independent implementations. Vendor- or client-specific control actions and private notifications MAY share the same authenticated `MEP-3` connection using `x.<vendor>.*` namespacing (for example `x.example.ranked` or `x.vendor.feature` for capability keys, custom `action.kind` values, or private `event` kinds):

- Custom commands MUST declare their `x.<vendor>.*` capability key in `need` so hosts that do not support the extension fail closed with `code: "unsupported_need"` and zero side effects.
- Controllers MUST ignore unknown `x.*` `event` frames that they do not recognize.
- `MEP-3` remains a low-frequency session and control plane, not a 60 Hz frame bus or memory debugger.
- Proven `x.<vendor>.*` extensions may graduate into core `MEP-3` once adopted by two or more independent implementations.

## 6. Threat Model

- **Local-only transport boundary:** `MEP-3` MUST NEVER listen on non-loopback network interfaces (`0.0.0.0`, `::`, or LAN IPs). POSIX sockets and descriptor files MUST use mode `0600` inside a `0700` per-user directory so other local OS users cannot connect or read the session token.
- **Session authentication:** Even on loopback TCP, any local process running as the same user (or a browser attempting DNS rebinding / cross-protocol fetch) could attempt to connect to `127.0.0.1:<port>`. Requiring an ephemeral 32-byte CSPRNG bearer token inside the `hello` NDJSON frame — compared in constant time — blocks unauthenticated local processes and cross-origin HTTP/WebSocket smuggling.
- **Fail-closed capability negotiation (`need`):** Older or stricter hosts (for example a tournament-locked host disabling `quit` or `load_savestate`, or a host without replay takeover) MUST fail closed with `unsupported_need` whenever any requested `need` flag is unsupported.
- **Receiver-owned trust:**
  - **Filesystem paths (`load_replay`, `load_savestate`):** Hosts MUST reject NUL bytes, verify the target is a readable regular file (not a FIFO/device), and enforce any host-configured sandbox or extension policy before opening it.
  - **Network targets (`join_room.endpoint`):** Hosts MUST treat controller-supplied endpoints as untrusted, validate schemes/origins against their own policy, and prompt the user if connecting to an unfamiliar endpoint.
  - **Destructive / state-replacing actions:** Hosts MAY refuse (`rejected` or `busy`) or show an in-game confirmation prompt before leaving an active match, joining a room, or quitting.
- **DoS resilience:** Hosts MUST enforce the `16 KiB` line limit before allocating unbounded buffers, cap concurrent controller connections (recommended max: `4`), bound pending command queues (recommended max: `64`), and perform all I/O non-blocking so 60fps simulation is never disrupted.

## 7. Clean-Room Conformance Test Vectors

Every compliant `MEP-3` parser MUST accept the following valid single-line NDJSON frames:

1. **`hello` (host/controller handshake):**
   ```json
   {"schema":"mep.handoff/1","type":"hello","protocol_version":1,"token":"0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef","client":{"name":"example-host","version":"1.0.0"},"capabilities":["focus","quit","load_replay","replay_takeover","load_savestate","start_match","join_room","resume","set_online"]}
   ```
2. **`command` (`focus`):**
   ```json
   {"schema":"mep.handoff/1","type":"command","id":"cmd-1","need":["focus"],"action":{"kind":"focus"}}
   ```
3. **`command` (`quit`):**
   ```json
   {"schema":"mep.handoff/1","type":"command","id":"cmd-2","need":["quit"],"action":{"kind":"quit"}}
   ```
4. **`command` (`load_replay` with `replay@frame` + takeover):**
   ```json
   {"schema":"mep.handoff/1","type":"command","id":"cmd-3","need":["load_replay","replay_takeover"],"action":{"kind":"load_replay","path":"/replays/battlefield-g1.slp","start_frame":1200,"takeover_frame":1320,"takeover_port":1}}
   ```
5. **`command` (`load_savestate`):**
   ```json
   {"schema":"mep.handoff/1","type":"command","id":"cmd-4","need":["load_savestate"],"action":{"kind":"load_savestate","path":"/scenarios/edgeguard-fox.state"}}
   ```
6. **`command` (`start_match`):**
   ```json
   {"schema":"mep.handoff/1","type":"command","id":"cmd-5","need":["start_match"],"action":{"kind":"start_match","stage":{"id":31,"slug":"battlefield"},"players":[{"port":1,"kind":"human","character_id":2,"character_slug":"fox","costume":0,"team":0,"tag":"P1"},{"port":2,"kind":"cpu","character_id":20,"character_slug":"falco","costume":1,"team":1,"cpu_level":7}],"rules":{"match_kind":"stock","stocks":4,"time_limit_secs":480,"teams":false,"pause":false}}}
   ```
7. **`command` (`join_room`):**
   ```json
   {"schema":"mep.handoff/1","type":"command","id":"cmd-6","need":["join_room"],"action":{"kind":"join_room","room_id":"ABCD-1234","role":"player","endpoint":"wss://relay.example.invalid/rooms"}}
   ```
8. **`command` (`resume`):**
   ```json
   {"schema":"mep.handoff/1","type":"command","id":"cmd-7","need":["resume"],"action":{"kind":"resume","resume_token":"rt_0194f2a8c9d0"}}
   ```
9. **`command` (`set_online`):**
   ```json
   {"schema":"mep.handoff/1","type":"command","id":"cmd-8","need":["set_online"],"action":{"kind":"set_online","state":"searching","queue":"unranked"}}
   ```
10. **`ack` (success with `resume_token`):**
    ```json
    {"schema":"mep.handoff/1","type":"ack","id":"cmd-3","ok":true,"code":"ok","message":"replay loaded","resume_token":"rt_0194f2a8c9d0"}
    ```
11. **`ack` (fail-closed `unsupported_need`):**
    ```json
    {"schema":"mep.handoff/1","type":"ack","id":"cmd-99","ok":false,"code":"unsupported_need","message":"unsupported capabilities: org.example.future"}
    ```
12. **Forward-compatible unknown action + `need` (MUST parse cleanly so the host can evaluate `need` and reply with `ack` `unsupported_need`):**
    ```json
    {"schema":"mep.handoff/1","type":"command","id":"cmd-99","need":["org.example.future"],"action":{"kind":"future_scenario","param":42}}
    ```
13. **`hello` with optional `pid` (outbound host handshake):**
    ```json
    {"schema":"mep.handoff/1","type":"hello","protocol_version":1,"token":"0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef","client":{"name":"example-host","version":"1.0.0"},"capabilities":["focus","quit"],"pid":48120}
    ```
14. **`event` (host -> authenticated controller private session update):**
    ```json
    {"schema":"mep.handoff/1","type":"event","event":"restarting","data":{"resume_token":"rt_0194f2a8c9d0"}}
    ```

Every compliant `MEP-3` implementation MUST reject (fail closed) the following cases:

1. **Wrong or missing `schema`:**
   ```json
   {"schema":"mep.handoff/2","type":"command","id":"cmd-bad","need":[],"action":{"kind":"focus"}}
   ```
2. **Unsupported `protocol_version` in `hello` (`protocol_version != 1`):**
   ```json
   {"schema":"mep.handoff/1","type":"hello","protocol_version":2,"token":"0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef","client":{"name":"h","version":"1.0"},"capabilities":[]}
   ```
3. **Empty or whitespace token in `hello`:**
   ```json
   {"schema":"mep.handoff/1","type":"hello","protocol_version":1,"token":"","client":{"name":"h","version":"1.0"},"capabilities":[]}
   ```
4. **Inconsistent `ack` (`ok: true` with non-`ok` code, or `ok: false` with `code: "ok"`):**
   ```json
   {"schema":"mep.handoff/1","type":"ack","id":"cmd-1","ok":true,"code":"rejected","message":"inconsistent"}
   ```
5. **Line exceeding 16,384 bytes (16 KiB):** MUST return a framing error before unbounded allocation.
6. **Non-loopback endpoint in `MEP3_HANDOFF` or descriptor:** e.g. `tcp://192.168.1.50:9000#<token>` or `0.0.0.0:9000:<token>` MUST be rejected.
7. **Unauthorized session token:** A controller presenting a mismatched token in `hello` MUST receive `ack` with `code: "unauthorized"` and be disconnected without executing any command.
8. **Unsupported `need` capability:** A command listing a capability not advertised by the host MUST receive `ack` with `code: "unsupported_need"` without executing `action`.
9. **Empty or whitespace `event` kind:**
   ```json
   {"schema":"mep.handoff/1","type":"event","event":"bad event","data":{}}
   ```

## 8. Open Questions for Peer Review

1. **Portable savestate format:** Should `load_savestate` remain host-specific by file extension/magic in v1, or should a future MEP define a cross-emulator / native-decomp snapshot header?
2. **Mod/pack preconditions (`pack_sha256` / `rules_hash`):** Should `start_match` or `join_room` carry an optional `MEP-1` pack digest or `MEP-4` simulation identity digest so hosts can verify content compatibility before loading?
3. **URI / deep-link wrapper:** Should a desktop URI scheme (e.g. `melee-handoff://...`) stay strictly out of scope (left to launchers translating into local `MEP-3` commands after user consent), or be documented as a non-normative appendix?
4. **Windows named pipe transport:** Is loopback TCP (`127.0.0.1:0` + 32-byte CSPRNG bearer token) sufficient on Windows, or should `transport.pipe` also be standardized with DACL restrictions?
