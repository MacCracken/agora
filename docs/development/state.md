---
name: agora State
description: Live state snapshot for the agora repo — volatile data refreshed every release
type: state
---

# agora — State Snapshot

> **Last refresh**: 2026-12-24 — **1.13.3 cut**: cyrius 6.7.24 and darshana 1.8.1, and the two things agora waited
> for on agnos: the poll sweep waits on readiness and the Descent's connect does not block (agnos ≥ 1.57.18). A
> first start on a new store no longer waits for a machine-wide `sync(2)`. `build/agora` 1,231,344 → 583,856 B, all
> toolchain. 293 tests.
> **Replace this paragraph each release — do not append to it.** History lives in [`CHANGELOG.md`](../../CHANGELOG.md) and git.

Per [first-party-documentation § CLAUDE.md](https://github.com/MacCracken/agnosticos/blob/main/docs/development/planning/first-party-documentation.md#claudemd), CLAUDE.md holds **durable rules**; this file holds **volatile state**. If a claim drifts within a minor's worth of work, it belongs here, not in CLAUDE.md.

---

## Next-session boot guide

1. **Where we are**: see § Version and § In-flight slot below.
2. **Where to read first**: this file, then [`roadmap.md`](roadmap.md) — the one forward-only plan, in
   release arcs to 2.0 and the 2.x network, and the single authoritative open-work list. Then the newest file
   in [`docs/audit/`](../audit/).
3. **What to build / test**: `CYRIUS_DCE=1 cyrius build src/main.cyr build/agora`; `cyrius test` (every
   `tests/*.tcyr`); `cyrius fuzz fuzz/telnet_iac.fcyr` and `fuzz/term_wrap.fcyr`; `docs/examples/run.sh` (the smokes, both serve
   models); `cyrius audit` (must exit 0); `benches/serve-bench.py all`; `scripts/check-version-sync.sh` and
   `scripts/check-toolchain.sh` before a cut. CLAUDE.md § Quick Start lists them all.
4. **What NOT to do**: don't commit / push (the user owns git); don't use `gh`; don't bump versions
   unprompted; demo handles are three-letter arcade names (`qix`, `pac`, `zax`, `dig`, `jst`), never
   `alice`.
5. **Traps a next session must not relearn** (each cost a cut to find; detail in the CHANGELOG entry named):
   - **Signals differ by target** [1.7.0]: blocking is *required* on Linux and *wrong* on agnos (mirshi
     delivers `pending AND NOT blocked`), and the sigset bit convention is off by one between them. A
     fork child inherits the blocked mask — every child calls `shutdown_signals_child_reset` first.
     agora's shutdown signalfd is hand-rolled **on purpose**; darshana's would block on agnos [1.8.0].
   - **`send_buf` ignores its fd in poll mode** — a write to a second socket (Descent) must bypass it.
     `send_buf` also carries protocol commands, so IAC doubling and sanitizing live in `send_text`,
     never in `send_buf` [1.6.4, 1.8.0].
   - **A stored 0xFF now renders `?`, not `IAC IAC`** — the sanitizer runs before the IAC pass; smoke 26
     pins it [1.8.0].
   - **The ingress filter must keep TAB / CR / LF** — it runs *before* EOL detection [1.6.5]. Echo is
     gated `!= Q_NO`, never `== Q_YES` (that breaks every client that never answers our WILL) [1.6.5].
   - **Allocator discipline is per command, not per arm** — converting a command's *arm* to the arena is
     not converting the command [1.6.3]; and a bare `alloc()` inside a *vendored stdlib* function is
     invisible to a `src/`-only grep (`dir_list`, `file_write_atomic`) — read the stdlib body before
     putting it on a per-line path [1.6.7, 1.7.0].
   - **Every `flock` is on a separate `.lock` file** — required, because `file_write_atomic`'s rename
     replaces the inode [1.7.0].
   - **`main.cyr` is testable since 1.8.2** — `tests/serve.tcyr` includes it under `#define AGORA_TEST`
     (its entry point is `#ifndef AGORA_TEST`). The module suite (`tests/agora.tcyr`) still does not.
   - **`+` joins two string LITERALS and nothing else** — `"a" + "b"` is one literal since cyrius 6.7.19 (it added
     the two pointers before). With a variable on either side, `+` is still pointer arithmetic. Mind a capped
     emitter with a long literal: `emit_cstr` writes all or nothing.
   - **Don't edit a shell script while bash is running it** — bash reads it incrementally; the 1.8.2 runner's
     first summary line was garbled that way.
   - **Verify a toolchain snapshot against its tag** before trusting a size or bench number —
     `~/.cyrius/versions/<ver>` can be a dirty working tree [1.6.7].
   - **The arena is a budget, not a free list** [1.8.1]: past 512 KB in one command every `cmd_alloc`
     silently becomes a leaking bare `alloc()`. Never `cmd_alloc` inside a per-post / per-user loop —
     use the stack. **Prove a command bounded with a poll-mode heap A/B** on a big store; reading the
     source missed both 1.8.1 HIGHs (vendored allocations, and per-iteration arena use).
   - **The stdlib can change a primitive's blocking behaviour under you** [1.8.1]: cyrius 6.6.7 made the
     agnos socket `sys_write` retry for up to 30 s, which silently broke `session_drain`'s bound at the
     1.8.0 pin move. On a toolchain bump, re-read the bodies of the syscall wrappers the serve loops use.
   - **One wait list for both targets** [1.13.3]: `serve_poll_fds` says what the sweep waits for; Linux gives the
     list to `poll(2)`, agnos to one epoll instance (`agnos_poll_wait`). A new socket or timer goes there, and
     never a socket the sweep will not read or write now, or the wait returns at once, for ever (`s25`; for the
     fork child's wait, `s26`).
   - **Ask agnos for a feature with a call that tells you** [1.13.3]: a kernel before 1.57.17 answers 0 to
     `epoll_ctl`'s SET and watches nothing, and the first version of the wait, gated on that answer, slept through
     every key on 1.57.16. `sys_power_source() >= 0` (agnos 1.57.18) is the question. Older kernels keep 1.13.2's
     sweep: `poll_tx_moving` yields while output MOVES, never on "has output", or a stalled reader holds it awake.
   - **`sync(2)` waits for the whole machine** [1.13.3]: the two index builds call it (`store_batch_sync`), only
     when they wrote something. Until then a first start on an empty store took seconds beside a busy disk.
   - **On agnos, "no wait" is a NEGATIVE ceiling** [1.12.3]: `sock_send_dl` #109 reads a 0 ceiling as NO
     ceiling (exactly #48, ~8 s per stall), so `session_drain_wait` passes -1, never 0. It also reads the
     stdlib's private `_agnos_sdl_ok` (1 = the call just made was #109) and calls `_agnos_sock_send_left`:
     re-read both on every toolchain bump (unchanged at 6.7.24). The kernel keeps one segment in flight, so a
     no-wait drain moves one segment per sweep; only make-room and the shutdown goodbye may wait
     (`SESS_DRAIN_WAIT_US`). The Descent's dial and the wait also use private names, `_agnos_sock_bind`,
     `_agnos_fd_conn`, `_agnos_fd_listen` and `_agnos_bswap32` [1.13.3].
   - **agnos has no `/dev`** [1.12.4]: entropy is `random_bytes` (getrandom #45), never a file open of
     `/dev/urandom`, which failed every login there until 1.12.4. Only a run on agnos shows this kind of
     gap: `python3 scripts/agnos-smoke.py` (manual; needs the sibling agnos and gnoboot builds) before any
     cut that touches an agnos path.
   - **A dropped client on agnos may hear about it late** [1.12.4, corrected 1.13.0 and 1.13.3]: a conn closed with
     bytes held into a zero window becomes a held FIN slot. The kernel gives up on it after five resends (~47 s).
     Since agnos 1.57.17 the peer's next segment then gets a RST; before, it was dropped in silence. Do not write
     an agnos check that waits for an EOF.
   - **Poll fairness is a per-sweep line budget** [1.8.1]: `process_rx(s, start, n, budget)` parks the
     rest of a recv in the slot. Anything new that dispatches lines must count against it (1.13.0: so does
     a page-stop key, which moves up to 128 KB of held output).
   - **A reply's index record lives on its PARENT's board** [1.13.1]: a reply on tech to `pub/1` is recorded in
     `pub/.replies/1` as `tech/<id>`, under both boards' locks (name order). A rebuild of one board's index reads
     every other board's posts; `replies_to` / `reply_index_read` still answer for this board only, the `_x`
     forms add the others. Parse any reference with `reply_ref_parse`, never `atoi`.
   - **The tx queue's length is not what may be sent** [1.13.0]: under the output gate (ADR 0034) the drain
     stops at `SESS_TX_HOLD`. Read `sess_tx_limit(s)`, never `SESS_TX_LEN`, when asking "is there output
     to send" (a POLLOUT asked for on the length would spin on a held queue, writable but with nothing to send). Telnet replies go through
     `send_proto`, which puts them ahead of a hold; a protocol byte sent with `send_buf` waits behind a page.
     A test session from `st_session` is marked greeted, or its first typed byte would send the MOTD.
   - **Door saves happen on every close path** [1.8.1] (`session_door_checkpoint`), a finished run
     removes its save, and a per-identity play lock (`<game>.lock`) guards each saved game.
   - **This file and `roadmap.md` are refreshed by hand**, but since 1.8.2 CI fails if this file does not name
     VERSION or (since 1.12.1) the roadmap still plans it or names no later next slot
     (`scripts/check-version-sync.sh`) — 1.6.6 and 1.7.1 both shipped without either being refreshed. The
     roadmap is forward-only: a shipped slot's section is deleted, and its header's "Next slot: **X.Y.Z**"
     moves on.
   - **Store files go through `store_open`** [1.9.0] (`arena.cyr`: `store_read_all`, `store_lock_open`,
     `store_append_locked`) — never `file_read_all` / a plain `file_open` on a store path, or a FIFO there
     hangs the poll server. A file that is *claimed* (a post, a handle) is created with `store_publish`
     (temp + fsync + `link`); one that is *replaced* (a save, the world, chat) with `store_write_atomic`.
   - **Fork-mode PSS depends on the binary's filesystem** [1.9.0]: the same build measures 54 KB per child
     from tmpfs (`/tmp`) and 62 KB from ext4. Run A/B builds from the same filesystem.
   - **`pkill -f <pattern>` can match the shell running it** — the pattern is in its own command line, and
     it kills the session's shell. Use `pgrep -a` to look, then kill by pid.
   - **Two indexes trust their own silence** [1.9.0, 1.9.1]: `.users/.by-handle/` and `<board>/.replies/`,
     each with a `.complete`. Anything written into the store by hand (a user dir, a post) is invisible to
     them until the index directory is deleted; the next `serve` rebuilds it. Both verify what they DO name.
   - **`is_dir` takes a `Str`, not a cstring** [1.9.0] (`path_str(p)`), and answers 0 for anything else —
     silently. Use `store_is_dir` / `store_name_exists` for cstring paths.
   - **Tests unlink what they `mknod`**, and `t_rmtree` unlinks before it lists. (Until cyrius 6.7.11 the stdlib's
     directory listing opened with plain `O_RDONLY`, so a FIFO left in a test store hung the next run.)
   - **A 16-hex `.admins` entry is a fingerprint, never a handle** [1.9.2] — handles may be 16 hex digits,
     and matching both ways lets anyone register an admin's fingerprint as a handle. Keep the split strict.
   - **`match`, `mod` and, since cyrius 6.7.x, `trait`, `const`, `true`, `false`, `do` and `dyn` are reserved words** — and `print(lit, N)` with a hand-counted N goes wrong silently
     (a stray byte); the 1.9.2 CLI uses `cli_put` (strlen).
   - **Echo depends on LINEMODE** [1.10.0]: with EDIT on, agora says WONT ECHO and the client echoes. Raw-socket
     smokes never agree LINEMODE, so they still see server echo — a smoke that agrees it must expect none.
   - **A subnegotiation counts only for an agreed option** [1.8.1] — a test or fuzz input that frames an SB
     without agreeing the option first is silently dropped and exercises nothing (the fuzz harness did this
     from 1.8.1 to 1.10.0).
   - **Telnet replies are queued whole or not at all** (`ts_tx_push_all`, `ts_tx_room`) [1.10.0] — never push a
     multi-byte unit byte by byte.
   - **A Descent visit is a session state** [1.11.0, ADR 0031]: while `MODE_DESCENT`, the session's receive
     buffer (`SESS_RX_OFF..SESS_RX_LEN`) holds client bytes owed to the MUD — they are NOT a parked
     remainder (the sweep must not treat them as one, or the wait spins) and never run as BBS commands. The
     readiness wait must not watch a socket the pump will not read (client while bytes are pending or the connect
     is under way; MUD while the client's queue is full), or it spins. `descent_events` is that rule, for both
     serve models [1.13.3]: until then each had its own copy, and both forgot the connect.
   - **A new door is checked by being added** [1.11.1]: give it the next GAME_* id, move `GAME_LAST`, add its
     registry block — `s13` then requires its slots to be consistent, drives it (with a save round trip) and
     fails if 200 drives leak; names, usage lines and the couch come from the registry. Release a door state
     only through `door_release_state` (it clears the borrowed world pointer first).
   - **A day-based door advances its day through the ration** [1.12.0, ADR 0032]: Smuggler's jet, Port
     Authority's `n`, The Handler's `e`, the Olympiad's `n` each call `door_ration_take` first, and a door that
     gains a new way to advance a day must too. Practice is never rationed. Smoke 10 plays a whole quarter, so it
     runs with `--door-days 0`; anything else that drives a saved run past ten days needs the same.
   - **Saves and worlds grow by appending** [1.12.0]: `save_get_i64` reads 0 past the end, so a field appended
     after the last one loads as 0 from an older save (the ration cells, Ashes' last-seen age). Ashes' world
     upgrades a v3 snapshot IN PLACE inside `ashw_valid`, which writes up to `ashw_byte_size()` bytes — its
     buffer must be that big whatever `len` is (`door_world_begin`'s is). Re-minting is how PA's v1 → v2 bump
     wiped worlds; don't repeat it.
   - **Decode's answer pool order is a replay contract** [1.12.0]: a seeded game draws its secret by index, so
     never re-sort or edit `decode_word_blob` (t258 pins its hash). Guesses go through the separate sorted list,
     regenerated by `scripts/gen-decode-guesses.py`.
   - **A smoke waits for the whole text it checks** [1.12.1]: reading "until `welcome`" and then requiring
     `welcome, qix` races the server's separate writes, which fork mode can deliver as separate segments.
     Smoke 37 failed CI that way on a two-core runner (and 4 in 5 locally under `taskset -c 0-1`). Wait on the
     exact needle, or read until the line goes quiet; reproduce CI-only flakes pinned to two cores. Likewise a
     smoke never sleeps a fixed time for a server to start: it waits for the port (the shell smokes' loop).
   - **Every wager draw goes through `wager_uniform`** [1.12.1, ADR 0033] — never `wager_uniform_csprng`
     directly (that is only the seed source and the no-context fallback), or the draw is off the record and
     unverifiable. A new betting table calls `wager_draw` (it starts its own audit trace), shows
     `wager_emit_fair` on its screen, and calls `wager_audit` after settling; a contest of several draws
     calls `wager_trace_begin` first. `st_login` in `tests/serve.tcyr` reloads the slot's globals, door mode
     included.
   - **Fork children keep SIGINT / SIGTERM blocked on purpose** [1.11.0]: drained by their own signalfd
     (`fork_child_arm`), which every wait in a child must include. On agnos a raw `syscall(7)` is `SYS_OPEN`:
     every poll is behind an agnos guard.
   - **`send_wrapped` sanitizes its buffer in place** [1.10.1] — so the wrap measures what the reader sees. Pass it
     scratch only (a stack row, an arena copy), never a literal or a buffer read again afterwards; trusted
     wire-ready bytes (a door frame, a literal) go with `TW_RAW`, which touches nothing. A raw-socket smoke sends
     no NAWS, so it never sees wrapping — one that agrees NAWS must expect it.

---

## Version

| Field | Value |
|---|---|
| **Released** | `1.13.3` (2026-12-24) — cyrius 6.7.24, darshana 1.8.1; agnos: a readiness wait and a Descent connect that does not block. Previous: `1.13.2` (2026-10-31) — agnos: the sweep yields while output moves |
| **In flight** | none — next is **1.14.0** (QUEST async PvP), see § In-flight slot |
| **Toolchain pin** | cyrius `6.7.24` (`cyrius.cyml [package].cyrius`; at 1.13.3 the local snapshot's 124 stdlib files were compared with the tag, `SOURCE_COMMIT` matches it, and the build ran the snapshot's `cycc`) |
| **Source of truth** | `VERSION` at the repo root |

## Build artifacts

| Artifact | Size (1.13.3) | Build line |
|---|---|---|
| `build/agora` | **583,856 B** (1.13.2: 1,231,344) | `CYRIUS_DCE=1 cyrius build src/main.cyr build/agora` |
| `build/agora-agnos` | 587,728 B (1.13.2: 1,223,872) | `CYRIUS_DCE=1 cyrius build --agnos src/main.cyr build/agora-agnos` |
| aarch64 | 2,130,944 B (1.13.2: 2,943,280) — aarch64 ELF does no DCE compaction, so its code segment is still 1.95 MB; its segments align to 64 KB, so it grows in steps | `cyrius build --aarch64 …` |

The release workflow publishes all three (`agora-<ver>-x86_64-linux`, `-aarch64-linux`, `-x86_64-agnos`)
with `SHA256SUMS` since 1.8.2.

Size history worth knowing: 14.57 MB at 1.6.6 → 2.01 MB at 1.6.7 (bundled sigil dropped ~12.6 MB of
banked `.bss` — not a DCE win) → 0.97 MB at 1.7.1 → 1.23 MB at 1.12.2–1.13.2 (bayan's Unicode tables, ~307 KB of
literals only dead code read) → 0.58 MB at 1.13.3. That last step is the toolchain's too: bayan 1.11.7 no longer
brings those tables, and since cyrius 6.7.21 `CYRIUS_DCE=1` drops the globals and literals only dead code reads as
well as the code. The data segment went from 583,824 to 87,816 B (164,448 without DCE), and the code from 643,912
to 492,072.

## Tests + benchmarks

| Surface | Status (1.13.3) |
|---|---|
| `tests/agora.tcyr` | **267** module tests (1.13.3: `t268` the index builds sync only what they wrote; src/test.cyr until 1.8.2; 1.12.1: t261–t262; 1.12.4: `t263` the CSPRNG nonce; 1.13.0: `t264` page ends, plain types, escape stripping; 1.13.1: `t265`–`t267` references, the cross-board index, the art whitelist) — also under `cyrius test --aarch64` (qemu) |
| `tests/serve.tcyr` | **26** serve-layer tests (1.13.3: `s25` what the sweep waits for, and how long, `s26` the fork child's wait during a visit — 25 mutants, all killed; 1.13.2: `s24` the agnos sweep's moving rule; 1.13.1: `s22` cross-board replies over the session, `s23` a raw board — 14 mutants, all killed) (1.11.1: `s13` registry conformance, `s14` world-pointer guard; 1.12.0: `s15` `--door-days`; 1.12.1: `s16` the wager audit trail; 1.12.3: `s17` make-room compacts before it drains; 1.13.0: `s18`–`s21` the page stop under poll and fork, the deferred greeting, the teletype — 15 mutants, all killed) (src/main.cyr over a socketpair; new at 1.8.2, mutation-checked) — also under qemu. The agnos arms (the send, the wait, the Descent's dial) compile only under `--agnos` and run only on an agnos kernel, so no test here reaches them: `scripts/agnos-smoke.py` does |
| `fuzz/telnet_iac.fcyr` | green plain, `--poison` and `--poison=ab` (CI runs plain + `ab` since 1.8.2); since 1.10.0 it agrees the client options before its structured subnegotiations, checks for torn replies, and drives 656 targeted LINEMODE frames |; since 1.11.0 a sixth pass drives the Descent negotiation observer (3,000 visits in split pieces, guard band) and the return resync (invariants 24 / 25)
| `fuzz/term_wrap.fcyr` | new at 1.10.1: the word wrap — 6,000 adversarial texts (6.1 MB) each wrapped four ways, seven invariants (nothing but whitespace dropped, breaks only at whitespace, no escape sequence split — by its own parser, chunk-size independence, rows within the width, identity when everything fits, no runaway); green plain and `--poison=ab`, in CI and release; 1.12.2 fixed two literal lengths in its debug-only report (the 6.7.18 linter's new check) |
| `docs/examples/` | **41** smokes (1.13.0: `40-terminal-pacing.py`, the output gate; 1.13.1: `41-cross-board.py`); at 1.13.3 the fork leg is 27/27 and the poll leg 40/40, with CI's skip lists; CI runs it per model |
| `scripts/agnos-smoke.py` | new at 1.12.4, **manual** (not CI): agora on an agnos kernel in QEMU, eleven checks since 1.13.3 (`serve`, `read`, `make-room`, `page`, `quiet`, `bystander`, `dropped`, `refused`, `silent`, `descent`, `xreply`). **11/11** on agnos 1.58.2 under KVM at 1.13.3. It measures latency, so run it at normal priority: at `nice 10` on a busy host `bystander` goes red for 1.13.2 as for 1.13.3, and its line says how long QEMU was kept from a CPU. Older builds go red where they should: 1.12.2 at `bystander`, 1.12.3 at `descent`, 1.13.2 at `silent`. Needs `../agnos/build/{agnos,rootfs}`, `../gnoboot/build/BOOTX64.EFI`, OVMF, qemu, openssl. Measurements: BENCHMARKS.md § agnos |
| `benches/bench_telnet.bcyr` · `bench_term.bcyr` | 5 parser benchmarks · 4 word-wrap benchmarks (1.10.1) — [`BENCHMARKS.md`](../../BENCHMARKS.md) |
| `benches/serve-bench.py` | accept rate, per-session memory, world lock, reply (`read` with and without replies; 1.9.1 index), unknown-handle login + first-start time (1.9.0) — BENCHMARKS.md § Serve-level baselines |
| `cyrius audit` | **exit 0** since 1.8.2 — fmt, lint (0 warnings), docs (every function documented), tests, bench — and a CI gate |
| Tree-wide deferral check | **0** untracked deferrals across `src/*.cyr` at 1.13.3 — `cyrius lint` takes one file, so loop the tree (CLAUDE.md § Closeout Pass) |

## In-flight slot

**None.** 1.13.3 took a patch slot for the toolchain and what it unblocked. Next is **1.14.0 — QUEST async PvP**,
the first of the 1.14.x door-depth arc. See roadmap § 1.14.0. Waiting on agnos: a send window (roadmap § Blocked).

## Recent shipped

- **1.13.3** (2026-12-24) — cyrius 6.7.18 → 6.7.24, darshana 1.7.0 → 1.8.1. On agnos ≥ 1.57.18 the poll sweep waits
  on readiness (`agnos_poll_wait`) and the Descent's connect no longer holds it for ~8 s. The index builds `sync(2)`
  only what they wrote. A key typed during a pending Descent connect no longer
  makes either model spin (`descent_events`). `build/agora` 1.23 → 0.58 MB. 293 tests.
- **1.13.2** (2026-10-31) — agnos: the poll sweep yields (`sched_yield` #44) instead of sleeping while a drain is
  moving bytes (`poll_tx_moving`), so the next segment goes on the ACK's interrupt: `read` 49 → 276–415 KB/s under KVM.
  The kernel's half filed with agnos. 290 tests.
- **1.13.1** (2026-10-31) — cross-board replies (ADR 0035: `<board>/<id>` references for `reply`, `read` and
  `--reply-to`; records in the parent board's index under both locks; readers see only what they may open) and
  raw boards (ADR 0036: `agora raw set`, a CSI whitelist for ANSI art). 289 tests, 41 smokes.
- **1.13.0** (2026-10-31) — the output gate (ADR 0034): a hold in the tx queue that the drain stops at, for page
  stops (`--More--`, `more on|off`), the Handler's 2400-baud teletype, and a greeting that waits for the terminal
  type (DUMB / UNKNOWN get no SGR). 284 tests, 40 smokes; agnos issue filed for the missing RST.
- **1.12.4** (2026-10-30) — `scripts/agnos-smoke.py` runs agora on agnos 1.57.14 in QEMU: the no-wait drain
  verified (1.12.2 stalled a bystander 23.8 s), the pacing measured (48 KB/s under KVM, not 73), logins fixed on
  agnos (`random_bytes`, not `/dev/urandom`), and the Descent's write to the MUD no longer waits. 279 tests,
  39 smokes.
- **1.12.3** (2026-10-30) — on agnos ≥ 1.57.13 the poll drain sends with `sock_send_dl` #109 and no wait (one
  segment per sweep); make-room and the shutdown goodbye make one send bounded at 250 ms; make-room compacts first.
  Four comments reworded (`account.cyr`, `arena.cyr`, two in `telnet.cyr`), so the tree-wide deferral check reads
  0. 278 tests, 39 smokes.
- **1.12.2** (2026-10-30) — toolchain cut: cyrius 6.7.9 → 6.7.18, darshana 1.3.0 → 1.7.0, `lib/` regenerated, the
  actions on their latest releases (checkout v7.0.1, upload-artifact v7.0.2, action-gh-release v3.0.3);
  `check-toolchain.sh` covers `lib/unicode/`; the directory-guard window closed by the stdlib. No behaviour change.
  277 tests, 39 smokes.
- **1.12.1** (2026-10-14) — provably fair wagers: committed session seeds (SHA-256 shown before a bet, revealed
  after; `fair`, `fair reveal`, `fair seed`), an append-only fsync'd audit log of real-stakes wagers, an
  independent verifier; the roadmap rebuilt as one forward-only plan to 2.0. Closes 1.12.x. 277 tests, 39 smokes.
- **1.12.0** (2026-10-13) — door content: the Olympiad's bout, stadion and regatta (market, a field growing 4 → 8),
  Decode/Words' 8,636-word guess dictionary, the daily ration (`--door-days`, default 10; Practice exempt; ADR
  0032), Ashes ages (the victor's laurel claimed and posted once; v3 worlds upgraded in place), per-ship dice
  in Port Authority's Universe. 274 tests, 38 smokes.
- **1.11.1** (2026-10-13) — enforced module invariants: one door release point (the borrowed world pointer
  cleared first), the chat couch and command names from the registry, `s13` / `s14` over every door. No visible
  change. 268 tests, 37 smokes.
- **1.11.0** (2026-10-13) — the Descent as a session state (a visit no longer freezes the poll server), the
  option resync on return (window width and LINEMODE echo survive a visit), readiness-driven poll loop (accepts
  50 → ~8,400/s), `AGORA_SERVE=epoll` refused, fork children leave with their parent. 266 tests, 37 smokes.
- **1.10.1** (2026-10-13) — terminal-aware output: door frames, `list`, `read`, chat and `help` wrapped to the
  NAWS width (byte-identical without one); `src/term.cyr` + a second fuzz harness; `list` under fork 16.2 →
  4.2 ms on 300 posts. 262 tests, 36 smokes.
- **1.10.0** (2026-10-13) — telnet conformance: DO LINEMODE + MODE / SLC answered + echo hand-off, AYT, a line
  editor for character-mode clients, NVT egress; the fuzz harness drives subnegotiation payloads again and
  found an SLC stack overflow before release. 257 tests, 35 smokes.
- **1.9.2** (2026-10-13) — board policy that means something (`known` members-only, `anon` anonymous
  posting), `.admins` by fingerprint (audit I9), `agora policy` / `agora admins`, chat channel cap (I10), the
  slot risk recorded. Closes the 1.9.x line. 249 tests, 34 smokes.
- **1.9.1** (2026-10-13) — the reply index: `read` 23.7 → 0.18 ms at 4,096 posts for a post with no replies,
  29.4 → 2.5 ms for a 409-reply thread; replies older than the newest 4,096 posts listed at last; a FIFO where a
  directory belongs no longer hangs the server. 246 tests, 33 smokes.
- **1.9.0** (2026-10-13) — durable posts + store hardening: store opens refuse symlinks and non-regular
  files (audit I11 — a FIFO hung the whole poll server), crash-safe post publish (temp + fsync + `link`),
  the handle index (unknown-handle login 16.98 → 0.16 ms at 3,000 users), `.admins` read to the end.
  244 tests, 32 smokes.
- **1.8.2** (2026-10-13) — tooling: the Closeout Pass in CI (smokes under both models, aarch64, audit,
  version / toolchain checks), `tests/serve.tcyr`, generated version string, serve-level baselines, and a
  ~40 ms Nagle stall fixed under fork, and a fork child no longer outlives a non-reading client by two
  extra send timeouts. 239 tests, 31 smokes.
- **1.8.1** (2026-10-12) — code audit + repair: poll fairness (16 pipelining clients: 13.7 s → 22 ms for a
  bystander) and unauthenticated heap growth (listings, login, `list`/`read` on big boards → 0 B/command);
  fail-closed `.policy`/`.admins`; door saves on every close path + a play lock; loader bounds; Descent
  visit bugs; fork connection cap. 232 tests, 30 smokes.
- **1.8.0** (2026-10-12) — cyrius 6.6.2 → 6.7.9 + darshana 0.9.0 → 1.3.0; stored text sanitized at
  egress (C1 via the wire, anything via the CLI, reaching readers' and the operator's terminals); 225 tests.
- **1.7.1** (2026-09-11) — cyrius 6.5.34 → 6.6.2, the `Result` value-form migration.
- **1.7.0** (2026-08-22) — clean shutdown (signalfd, both serve models), crash-safe door / world / chat
  writes, both poll holes, the IAC fuzz harness.

Everything earlier: [`CHANGELOG.md`](../../CHANGELOG.md) (the roadmap is forward-only since 1.12.1 and keeps no shipped history).

## Consumers

None. agora is a binary (telnet server), not a library. The v2.x self-distribution pillar would make it a
distribution channel for the rest of AGNOS, at which point downstream verification becomes load-bearing.

## Verification hosts

| Host | Role | Status |
|---|---|---|
| Workstation (Linux x86_64) | primary dev + smokes | ✅ active |
| archaemenid (iron NUC, AGNOS) | 1.0 release-gate validation | ✅ validated 2026-05-23 (criteria #3 + #4) |
| aarch64 | cross-arch | qemu-user in CI since 1.8.2 (build + both suites); no hardware run |

## Dependencies

| Dep | Used for | Version | Notes |
|---|---|---|---|
| cyrius stdlib | everything | 6.7.24 | 25 named modules (`cyrius.cyml [deps].stdlib`); `lib/` is generated, never committed |
| **darshana** | SGR composers + egress sanitizer | **1.8.1** (git dep, frozen v1 API) | `tty_sgr_buf`, `tty_sgr_reset_buf`, `tty_sanitize_buf`; termios / signalfd surface deliberately unused. 1.7.0 → 1.8.1: the sanitizer takes plain ASCII eight bytes at a time, same output |
| **sigil** | Ed25519 + SHA-256 + hex (auth) | 3.14.9 (bundled in the 6.7.24 stdlib) | |
| **bayan** | u256 for sigil (agora calls none of it) | 1.11.7 (bundled in the 6.7.24 stdlib) | its Unicode tables no longer reach the binary |
| bannermanor | MOTD banners | 1.0.1 | output baked into the MOTD at M2-A; the crate is not a build dep |
| kii / sankoch | M3 inline images / M4 stored-file deltas | — | gates met, no consumer; nothing in `src/` references them |
| agnos kernel | the AGNOS target | ≥ 1.57.18 for the readiness wait and the connect that does not block; ≥ 1.57.13 for the no-wait send; older ones keep a fallback for each | the store runs on its ext2 (`scripts/agnos-smoke.py`: `xreply`) |

## Source surface (1.13.3, lines)

| File | Lines | Holds |
|---|---:|---|
| `src/main.cyr` | 7,086 | argv dispatch + CLI verbs; both serve models (fork / poll; readiness waits, the fork child's signalfd + PDEATHSIG), session pool + context swap; `process_rx` line dispatch + the poll line budget; login flow; send path (`send_buf` / `send_text` / `send_wrapped` / `write_text`) and the output gate (ADR 0034); the deferred greeting; door / chat glue; the Descent as a session state (`descent_begin` / `descent_pump` / `descent_leave`); door save lifecycle; N1 shutdown |
| `src/telnet.cyr` | 1,249 | RFC 854 IAC parser (AYT, EC / EL events), RFC 1143 Q-method, NAWS / TERMINAL-TYPE subnegotiation, RFC 1184 LINEMODE server side (MODE + echo hand-off, SLC, FORWARDMASK refused) — only for agreed options; the Descent negotiation observer + return resync (1.11.0) |
| `src/term.cyr` | 513 | terminal-aware output (ADR 0030): display width (UTF-8, wide / zero-width, TAB stops, escape sequences) and the resumable word-wrap state machine `send_wrapped` drives; page ends, plain terminal types, escape stripping (ADR 0034) |
| `src/board.cyr` | 2,361 | post storage + RFC-822 headers (PostHeaders ABI), boards, threading + the reply index (ADR 0027) and cross-board references (ADR 0035), policy modes + read gate (ADR 0028) / admins (fail closed; streamed; fingerprint entries), `flock` helpers, the directory workspace (`store_dir_scan`, FIFO-guarded), egress sanitize rule (ADR 0024), raw boards' art whitelist (ADR 0036) |
| `src/account.cyr` | 799 | fingerprint, handle validation, user dirs, keyfiles, nonce / signature parse, From-header extraction, the register lock, the handle index (ADR 0026) |
| `src/arena.cyr` | 379 | per-command scratch arena (ADR 0021), the store file primitives: `store_write_atomic`, `store_open` / `store_read_all` / `store_lock_open` / `store_append_locked`, `store_publish` (ADR 0025) |
| `src/door.cyr` | 924 | door framework (ADR 0009): PRNG, saves (+ remove / quarantine / play lock), world transactions, leaderboards, `emit_*` render, descriptor registry (ADR 0020), `DD_FREE` (ADR 0022), the daily ration (ADR 0032) |
| `src/smuggler.cyr` · `src/port_authority.cyr` · `src/handler.cyr` | 1,355 · 1,703 · 1,456 | the three 1.1.0 doors + their 1.2.0 Universe layers |
| `src/quest.cyr` · `src/olympiad.cyr` · `src/ashes.cyr` | 953 · 1,431 · 1,486 | QUEST (LORD homage), Olympiad (`compete()` + four event descriptors, the market), Ashes of Empire (async shared-world strategy; ages) |
| `src/decode.cyr` · `src/decode_words.cyr` | 742 · 85 | Decode engine (Mastermind / Wordle) + the 532-word answer pool and the 8,636-word guess dictionary (one 43 KB line) |
| `src/wager.cyr` | 566 | shared wagering primitive (ADR 0013) + provably fair draws, the audit record (ADR 0033) |
| `src/chat.cyr` | 451 | chat area ring transcript (ADR 0011) |
| `src/eliza.cyr` · `src/parry.cyr` · `src/jabberwacky.cyr` | 911 · 529 · 565 | the three chatbots (ADR 0012, 0015) |
| `src/descent.cyr` | 322 | Descent MUD gateway (ADR 0017 / 0031): endpoint parsing + non-blocking dial / connect check / one read / one write — the pump lives in `main.cyr` |
| `tests/agora.tcyr` · `tests/serve.tcyr` | 8,683 · 2,168 | the module suite · the serve-layer suite (includes `main.cyr`) |

## Cross-references

- [`roadmap.md`](roadmap.md) — the forward plan: release arcs to 2.0, the 2.x network, blocked work.
- [`../doc-health.md`](../doc-health.md) — doc currency across the tree.
- [`../../CLAUDE.md`](../../CLAUDE.md) — durable rules / process / conventions.
- [`../../CHANGELOG.md`](../../CHANGELOG.md) — per-tag chronology.
