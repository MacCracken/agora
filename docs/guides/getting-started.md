# Getting Started

> **Last Updated**: 2026-12-24 (1.13.3)

Build agora, run the tests, start the listener, browse anonymously, then come back authenticated to post. It runs on Linux (x86_64 or aarch64) and on AGNOS; there is no macOS or Windows build yet.

For the *why* behind any decision below, follow the ADR links — this guide stays prescriptive.

---

## Prerequisites

- **Cyrius toolchain — the version pinned in [`cyrius.cyml`](../../cyrius.cyml) `[package].cyrius`** (pinned in [`cyrius.cyml`](../../cyrius.cyml)). Install with:

  ```sh
  curl -sSf https://raw.githubusercontent.com/MacCracken/cyrius/main/scripts/install.sh | sh
  ```

  Confirm: `cyrius --version` matches the pin (a mismatch prints a drift warning).

- **Linux x86_64 or aarch64**, or **AGNOS** (build with `cyrius build --agnos`, served under mirshi with `--net-listen-any`; shipping since 1.5.0 — note that agora always uses the poll serve model there). There is no macOS or Windows build yet. The stdlib has sockets for both now ([ADR 0001](../adr/0001-cross-platform-listener-decoupled-from-agnos.md)); what each port still waits for is in the [roadmap](../development/roadmap.md), § Blocked.
- **A telnet client.** `telnet`, `nc`, or `socat - TCP:host:port` all work; agora speaks RFC 854 + 1143 + 1073 + 1091 + 1184. Since 1.10.0 a client that speaks LINEMODE (GNU / BSD `telnet`) edits each line locally and sends it on Enter; a character-mode client (`nc`, most BBS clients) is echoed by the server, and Backspace / Delete correct the line there ([ADR 0029](../adr/0029-telnet-conformance.md)). Since 1.10.1 a client that reports its window size (NAWS — `telnet` does, from your terminal) gets door screens, post lists, posts and chat wrapped between words to fit, re-fitted when you resize; `nc` reports none and sees lines as written ([ADR 0030](../adr/0030-terminal-aware-output.md)).
- **(Optional)** `openssl` ≥ 3.0 if you want to script telnet authentication — see [Authenticated telnet](#authenticated-telnet) below.

---

## Build

```sh
cd agora
cyrius build src/main.cyr build/agora
```

The result is a static ELF. With `CYRIUS_DCE=1` the compiler drops the code and data that nothing reaches. On x86_64 and AGNOS that leaves about a third of the size, and the releases build those two that way; on aarch64 it saves little so far:

```sh
CYRIUS_DCE=1 cyrius build src/main.cyr build/agora
```

Live binary size lives in [`docs/development/state.md`](../development/state.md).

---

## Run the tests

```sh
cyrius test
```

Expect **0 failures** (the suite was 80 tests at 0.9.0 and has grown with every cut; `docs/development/state.md` carries the current count). The suite covers the IAC parser (t01–t24, RFCs 854 / 1143 / 1073 / 1091 / 1184), post storage + threading (t25–t49), accounts (t50–t63), the From header + per-board policy (t64–t70), and the 0.7.0 audit regressions (t71–t78). t79 + t80 are the 0.8.x audit-followup regressions (keyfile mode bits + board existence).

---

## Start the listener

```sh
./build/agora serve 2323
```

agora prints a few status lines and the listener parks on port 2323; each telnet client is greeted with the ANSI MOTD. agora serves with one of two models, chosen at startup ([ADR 0023](../adr/0023-dual-serve-model.md)). On Linux the default is **fork-per-connection** ([ADR 0007](../adr/0007-fork-per-accept-concurrency.md)) — one process per connection, up to 64 at once (since 1.8.1). Set `AGORA_SERVE=poll` for the single-process multiplex, which serves up to 64 sessions from one process and is the only model on AGNOS; any other value is refused (since 1.11.0 — `epoll` used to mean `poll` silently). **Ctrl-C (or `kill`) shuts either model down cleanly since 1.7.0** — sessions are told, drained and closed rather than cut off, and since 1.8.1 a player's in-game progress is saved on the way out (as it is on any disconnect). Since 1.11.0 fork-mode connection processes are told too, and end with their parent even if it crashes ([ADR 0031](../adr/0031-descent-session-state.md)).

Storage defaults to `./agora-data/`. Override with `--store <path>`. Custom MOTD: `--motd <path>` (4 KB ceiling).
Door pacing: `--door-days <n>` caps the game days a saved door run (Solo or Universe Smuggler's Ledger, Port
Authority, The Handler, the Olympiad) advances per UTC day — default 10, `0` for no cap, `2` for the old BBS
rhythm; Practice runs are never capped (since 1.12.0, [ADR 0032](../adr/0032-daily-ration.md)). The startup
lines show the setting in force.
Wagers are provably fair (since 1.12.1, [ADR 0033](../adr/0033-provably-fair-wagers.md)): each betting screen
shows the SHA-256 commitment of the seed the draws come from, and `fair` at the prompt shows it in full,
`fair reveal` reveals it, and `fair seed <text>` sets your own client seed. Every Solo or Universe wager is a
line in `<store>/.games/wagers`; check a log with `scripts/verify-wagers.py <store>/.games/wagers`.

```sh
./build/agora serve 2323 --store ./bbs --motd ./motd.txt
```

---

## Default policy: anon-read, auth-post

agora's M6 default is **anonymous reads, authenticated writes**. Unauthenticated CLI / telnet sessions can list and read every board; they cannot `post` or `reply` until they register a key and authenticate ([ADR 0006](../adr/0006-identity-model.md) § Specifics). Operators set per-board policy with `agora policy` (see [Per-board policy](#per-board-policy) below): since 1.9.2 a board can be members-only (`known` — login to read), open to anonymous posts (`anon`), or admin-only.

The in-session commands (mirroring `help`):

| Command | Effect | Anon? |
|---|---|---|
| `boards` | list main + named boards with post counts | ✅ |
| `enter <name>` | switch to a named board | ✅ existing only |
| `leave` | return to main | ✅ |
| `list` | list post IDs in the current board | ✅ |
| `read <id>` | print a post (with replies); `read <board>/<id>` reads one on another board | ✅ |
| `post` | compose; terminate with `.` on a line by itself | ❌ |
| `reply <id>` | compose a reply (auto-prefixes `Re:`); `reply <board>/<id>` replies here to a post on another board | ❌ |
| `login <handle>` | start a sigil Ed25519 challenge/response | ✅ |
| `whoami` | print bound identity or `anonymous` | ✅ |
| `more [on\|off]` | stop long output a screenful at a time (`--More--`; on by default) | ✅ |
| `quit` | close the session | ✅ |

Replies can cross boards since 1.13.1 ([ADR 0035](../adr/0035-cross-board-replies.md)). On `tech`, `reply pub/1` writes
a reply on `tech` whose parent is `pub`'s post 1. `read` shows a reply's parent (`Reply-To: pub/1`) and a post's
replies (`Replies: 2, tech/5`) as you would type them from the board you are on. A reply on a members-only board is
listed only to readers who could open that board.

Since 1.13.0 ([ADR 0034](../adr/0034-output-gate.md)) output that does not fit the window stops at
`--More-- (Enter; q to stop)`. Enter (or any key but `q`) shows the next screenful; `q` drops the rest. It needs a
client that reports its window (telnet's NAWS) of 5 rows or more. `more off` turns it off for the session, which
a script that reports a window and pipelines commands should do first. Two other things follow the terminal you
connect with: a terminal that names itself `DUMB` or `UNKNOWN` gets no colour, and the Handler's cables come over
at 2400 baud (any key skips to the end).

Anonymous sessions trying to `post` or `reply` get `auth required — run 'login <handle>' first`. Anonymous `enter <newname>` on a board that doesn't exist gets `auth required to create new boards` (0.8.3, audit M4). Connect, run `boards` / `list` / `read 1` to confirm read paths work, then come back authenticated.

---

## Authenticated flow

agora's identity model is Ed25519 challenge/response via sigil ([ADR 0006](../adr/0006-identity-model.md)). The setup is the same for both CLI authoring (`--as <handle>`) and telnet `login <handle>`:

1. Generate a keyfile (32-byte raw seed, mode 0600):

   ```sh
   ./build/agora keygen --key ~/.agora/key
   ```

   agora warns to stderr if it later loads a keyfile whose mode lets group / other read it (0.8.1, audit L1 — doesn't refuse, since containerized deployments may legitimately mount world-readable secrets).

2. Register the keyfile's pubkey under a handle in the store:

   ```sh
   ./build/agora register --handle qix --key ~/.agora/key --store ./bbs
   ./build/agora whoami --key ~/.agora/key --store ./bbs
   # → qix <fp16>
   ```

   Handles are 1–32 bytes of `[a-z0-9_-]` (not `anonymous` / `system` / `admin`); the fingerprint (`fp16`) is the lowercase hex of the first 8 bytes of `sha256(pubkey)`. Registry lives at `<store>/.users/<fp16>/`.

3. Author a post from the CLI under that handle:

   ```sh
   echo "signed by qix" | ./build/agora post \
     --as qix --key ~/.agora/key --store ./bbs --subject "authored post"
   ./build/agora read 2 --store ./bbs
   # → From: qix <fp16>
   # → Subject: authored post
   # →
   # → signed by qix
   ```

4. Log in over telnet:

   ```
   > login qix
   challenge: <nonce_hex>
   reply with: auth: <128-hex-ed25519-sig over "agora-login:" + challenge>
   ```

   Sign the literal string `agora-login:<nonce_hex>` with the keyfile's Ed25519 seed and reply with `auth: <hex>`. The full scripted flow lives at [`docs/examples/05-telnet-login.sh`](../examples/05-telnet-login.sh) — it wraps the 32-byte seed in a PKCS#8 envelope so `openssl pkeyutl -sign -rawin` accepts it, then drives the wire from bash.

   Server validates with `ed25519_verify` (sigil); on success the session binds `g_session_fp` + `g_session_handle` and subsequent posts pick up the `From:` header automatically.

   The parked challenge expires after 30 seconds (0.7.0 audit M6 — independent of the 60 s slowloris socket timeout).

---

## Per-board policy

Each board can carry a `.policy` file and an `.admins` file ([ADR 0028](../adr/0028-board-policy-modes.md),
amending [ADR 0006](../adr/0006-identity-model.md)). Since 1.9.2 every mode means something:

| Mode | Who reads (`enter` / `list` / `read`) | Who posts |
|---|---|---|
| `open` (default) | anyone | any logged-in user |
| `known` | **members only** — a logged-in user | a logged-in user |
| `anon` | anyone | **anyone, anonymous sessions included** |
| `admin` | anyone | only the board's `.admins` |

No `.policy` file → `open`. A `.policy` that cannot be read, or that names no mode, **fails closed**: the
board is admin-only for posting and members-only for reading, and the server warns on stderr. `anon` is an
explicit opt-in — use it for a feedback or guest board, not for a busy one.

Set them with the operator CLI (or edit the files — the format is unchanged):

```sh
agora policy set announce admin --store ./bbs     # creates the board if needed
agora admins add announce qix --store ./bbs       # writes qix's FINGERPRINT
agora admins list announce --store ./bbs
agora policy get announce --store ./bbs
agora policy set feedback anon --store ./bbs
agora policy set staff known --store ./bbs
```

`announce` is now admin-only: non-`qix` registered users get `post denied by board policy`, anonymous
sessions `auth required`. **`.admins` entries are fingerprints** when written by `agora admins add`: the
right follows the key, so if qix's key re-registers under another handle and someone else takes `qix`, the
newcomer is not an admin. A line that is a handle still works, but carries that risk. Anonymous sessions see
a `known` board as `members only` in `boards` and cannot enter it.

Anonymous sessions cannot create new boards over telnet (0.8.3, audit M4) — `enter <newname>` returns `auth required to create new boards`.

### Raw boards (ANSI art)

Every board sanitizes what it shows ([ADR 0024](../adr/0024-egress-text-sanitization.md)): an escape sequence in a
post reaches the reader as `?`. An operator can make a board carry ANSI art instead (1.13.1,
[ADR 0036](../adr/0036-raw-boards.md)):

```sh
./build/agora raw set art on --store ./bbs     # writes art/.raw
./build/agora raw get art --store ./bbs        # art: on
```

On a raw board a post body keeps its ESC bytes. Reading it sends colour (SGR), cursor moves, positioning and
erase as written. Everything else is still neutralized: window titles, the clipboard (OSC 52), any query the
terminal would answer, and mode switches. A terminal that names itself `DUMB` gets the art's text without its
escapes. Art must be UTF-8, so convert CP437 art before posting it. `agora post` stores its stdin body as it is,
so `agora post --board art --as qix --key ~/.agora/key < logo.ans` works for UTF-8 art. `raw set art off` turns the board back into an
ordinary one.

---

## Concurrency

agora has two serve models ([ADR 0023](../adr/0023-dual-serve-model.md)): on Linux the default forks per connection ([ADR 0007](../adr/0007-fork-per-accept-concurrency.md)), capped at 64 live connections since 1.8.1; `AGORA_SERVE=poll` (the only model on AGNOS) multiplexes up to 64 sessions in one process and gives each session one command per sweep, so one client's pipelined burst cannot stall the rest; since 1.11.0 it waits on readiness rather than a 20 ms tick, and a player in the Descent no longer holds up everyone else. To confirm the fork model:

```sh
# In one terminal:
./build/agora serve 2323 --store ./bbs

# In three more:
nc localhost 2323
nc localhost 2323
nc localhost 2323
```

Each session sees its own banner, its own `g_session_*` slots, and its own bump-allocator arena. A non-blocking `waitpid(-1, NULL, WNOHANG)` loop at the top of every accept iteration drains zombies. See [`docs/examples/04-concurrent-smoke.py`](../examples/04-concurrent-smoke.py) for a scripted version.

---

## Where to go next

- [`docs/development/roadmap.md`](../development/roadmap.md) — what is planned, what is blocked, and what will not be done.
- [`docs/development/state.md`](../development/state.md) — live state snapshot (version / size / in-flight slot / boot guide).
- [`docs/examples/`](../examples/) — runnable smoke scripts for each major surface.
- [`docs/adr/`](../adr/) — the architecture decision records (0001–0036) — the listener, storage and identity foundations, the door / universe / chat subsystems, the wager and decode primitives, the Descent gateway, the dual serve model, the allocator decisions, the output gate, cross-board replies and raw boards.
- [`CLAUDE.md`](../../CLAUDE.md) — durable agent / contributor process rules.
- [`CHANGELOG.md`](../../CHANGELOG.md) — per-tag chronology.
