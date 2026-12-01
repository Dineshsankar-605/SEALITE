# Tasks: SeaLite Kiroween Submission

Rules for every task:
- Do not edit the Gemini model IDs in `server.py` (GC-2).
- Do not weaken the safety rules in `product.md` (GC-1).
- Never delete or overwrite the real `offline_cache.db` (GC-4).

- [x] 1. Test suite (do this first, so later tasks are checked by it)
  - [x] 1.1 Create `requirements-dev.txt` with `-r requirements.txt`, `pytest`, and `hypothesis`. Run `pip install -r requirements-dev.txt`. _Req 2.1_
  - [x] 1.2 Create `tests/conftest.py`:
    - the `sys.path` setup
    - the Hypothesis profile (`max_examples=200`, `deadline=None`)
    - the session-autouse `_guard_real_db` fixture (hash check plus redirecting `DB_PATH`)
    - the `seeded_template` fixture
    - the `fresh_db()` context manager

    _Req 2.2, 2.3_
  - [x] 1.3 In `tests/test_protocol.py`, add example tests for verified packs: ASCII payloads, `\r\n.\r\n` terminator, and a 1-to-1 selector match with `PRELOADED_PACK_SELECTORS` (15 each, no duplicates). _Req 2.4–2.6_
  - [x] 1.4 Add example tests for `route_request` with `/ping`, `/`, and `/water`:
    - CRLF-only line breaks and the terminator
    - 4 tab-separated fields per menu line
    - type character in {i, 0, 1} and port 7070
    - `/water` text selectors are all in `PRELOADED_PACK_SELECTORS`

    _Req 2.7–2.9_
  - [x] 1.5 Add the strategies (`FTS_NOISE`, `hostile_text`, `PACK_VOCAB`, `unrelated_query`) and property P1, which checks that hostile input never raises and keywords stay well-formed. _Req 2.10_
  - [x] 1.6 Add property P2: vocabulary-disjoint queries return `found=False`, `"none"`, and the `NO VERIFIED OFFLINE MATCH` message. _Req 2.11_
  - [x] 1.7 Add properties P3 (verified rows never overwritten) and P4 (no rows for `ERROR:` or `AI Error:` payloads, including those with leading whitespace). Each example uses `fresh_db()`. _Req 2.12, 2.13_
  - [x] 1.8 Add property P5: `clear_live_cache()` returns the live count, leaves 0 live rows, and keeps the 15 verified rows and their FTS rows. _Req 2.14_
  - [x] 1.9 Run `python -m pytest`. Confirm all tests pass and the real `offline_cache.db` hash is unchanged. Report any real failure instead of loosening the test. _Req 2.15_

- [x] 2. Local launcher `demo.py`
  - [x] 2.1 Implement the constants, `ServerStartupError`, `ensure_seeded`, `port_accepts`, `check_port_free`, and `warn_if_no_api_key`. _Req 1.1–1.4, 1.8_
  - [x] 2.2 Implement `start_server` (log to `server.log`, process-group flags), `wait_until_ready` (cert plus port, early-exit detection, 15 s timeout), and `stop_server` (terminate, wait 5 s, kill). _Req 1.5–1.7, 1.10_
  - [x] 2.3 Implement `main()`: `chdir(ROOT)`, run the client in the foreground, return the client's exit code (130 on Ctrl+C, 1 on startup error), and run `finally: stop_server`. _Req 1.9–1.11_
  - [x] 2.4 Add `server.log` to `.gitignore`. _Req 4.7_
  - [x] 2.5 Check manually, recording results in the task notes:
    - a fresh start with no DB or certs seeds the DB and creates certs
    - Ctrl+Q leaves no `python server.py` process
    - a busy port 7070 gives the clear error
    - a failing server (for example, a missing dependency) gives the early-exit error

- [ ] 3. Browser sandbox
  - [x] 3.1 Create `web_demo.py`, reusing the `demo` functions:
    - `PORT` and `PUBLIC_URL` handling
    - a shell-quoted `sys.executable` command for `client.py`
    - the `textual_serve.server.Server(...)` call inside `try/finally: stop_server`

    _Req 3.1–3.5_
  - [x] 3.2 Create the `Dockerfile` (python 3.12-slim, non-root UID 1000, `EXPOSE 7860`, exec-form CMD) and the `.dockerignore`. _Req 3.6–3.8_
  - [ ] 3.3 (NOT RUN: Docker is not installed on the dev machine. web_demo.py was verified natively: HTTP 200, websocket URL ws://localhost:<port>/ws, a websocket session rendered the SEALITE UI, and server :7070 was up.) If Docker is available, run `docker build -t sealite .`, then `docker run --rm -p 7860:7860 -e GEMINI_API_KEY sealite`. Open http://localhost:7860, check that F2 packs load, and check that the image has no `key.pem` (`docker run --rm sealite ls`). If Docker isn't available, say so; don't claim it was verified.

- [x] 4. Submission docs
  - [x] 4.1 Create `benchmark.py` as described in design.md. Run it (with `--https` if the network is available) and keep its output for the README. _Req 4.3_
  - [x] 4.2 Create `README.md` with these sections: Problem, Architecture (ASCII), Bytes on the wire, Quick start (`python demo.py`), Browser demo and Docker, Tests (`pip install -r requirements-dev.txt`, `python -m pytest`), Safety disclaimer, public-demo caveats, and License. _Req 4.2–4.4_
  - [x] 4.3 Create `LICENSE` with the MIT text and `Copyright (c) 2026 Dinesh S`. _Req 4.1_
  - [x] 4.4 Update `.kiro/steering/structure.md` with the new files, `server.log`, and the port added to the "keep in sync" list. Update `.kiro/steering/tech.md` with the dev install, `pytest`, `demo.py`, `web_demo.py`, and Docker commands, plus the `PORT` and `PUBLIC_URL` variables. Keep the Gemini note unchanged. _Req 4.5, 4.6_

- [x] 5. Final check
  - [x] 5.1 Run `python -m pytest`, check that `server.py` still contains the three model IDs in their original order, and confirm that no secret appears in any committed file.

- [x] 6. Case-variant verified-pack hardening (approved), as described in design.md "Case-variant hardening"
  - [x] 6.1 Add property P6 to the tests. After `save_to_cache()` runs on any case variant of a preloaded selector, there should be no new row, and the exact lookup should return the verified row. The "no new row" check fails against the current code.
  - [x] 6.2 Make `save_to_cache()` compare selectors case-insensitively, and make the exact-match query in `search_offline_cache()` prefer `verified_pack` rows. Re-run `pytest`.
