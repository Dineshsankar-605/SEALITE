# Requirements: SeaLite Kiroween Submission

## Introduction

This spec finishes SeaLite for the Kiroween "Resurrection" category with four deliverables:
1. A one-command local launcher (`demo.py`).
2. A protocol and safety test suite using property-based tests (`tests/test_protocol.py`).
3. A browser sandbox deployment (`web_demo.py`, `Dockerfile`).
4. Submission docs (`LICENSE`, `README.md`, steering updates).

### Global constraints
- **GC-1:** The safety principles in `.kiro/steering/product.md` must not be weakened by any change.
- **GC-2:** The Gemini model IDs in `server.py` (`gemini-3.5-flash-lite`, `gemini-3.8-flash`, `gemini-3.6-flash`) must not be modified, reordered, or removed.
- **GC-3:** No secret (`GEMINI_API_KEY`, `key.pem`) may be written into source, logs, docs, or a Docker image.
- **GC-4:** No deliverable may delete or overwrite the developer's real `offline_cache.db`, except by the existing explicit `python seed_cache.py` command.
- **GC-5:** `requirements.txt` stays runtime-only. Test tools go in `requirements-dev.txt`.

---

## Requirement 1: Single-command local launcher

**User story:** As a judge or new user, I want to run `python demo.py` once, so that the server and the TUI start without manual setup.

### Acceptance criteria
1.1 WHEN `demo.py` starts AND `offline_cache.db` does not exist THEN the launcher SHALL call `seed_cache.seed_database()` before starting the server.
1.2 WHEN `offline_cache.db` already exists THEN the launcher SHALL NOT reseed it, so live cache entries are preserved.
1.3 The launcher SHALL resolve all paths relative to its own folder, so it works when started from any working directory.
1.4 WHEN port 7070 already accepts TCP connections before launch THEN the launcher SHALL exit with a clear error naming the port. It SHALL NOT start a second server.
1.5 The launcher SHALL start `server.py` as a background subprocess using `sys.executable`. Server stdout and stderr SHALL go to `server.log`, not the terminal.
1.6 The launcher SHALL wait until `cert.pem` exists AND port 7070 accepts a TCP connection.
1.7 IF the server is not ready within the startup timeout (15 s) OR the server process exits early THEN the launcher SHALL stop the server (if running), print an error that names the cause and points to `server.log`, and exit with a non-zero code.
1.8 WHEN `GEMINI_API_KEY` is not set THEN the launcher SHALL print a warning that live AI answers will fail and offline verified packs still work. It SHALL continue.
1.9 WHEN the server is ready THEN the launcher SHALL run `client.py` in the foreground with `sys.executable`, attached to the current terminal.
1.10 WHEN the client exits for any reason (Ctrl+Q, crash, Ctrl+C) THEN a `finally` block SHALL terminate the server, wait up to 5 s, and kill it if it is still alive.
1.11 The launcher's exit code SHALL be the client's exit code on normal exit.

## Requirement 2: Protocol and safety test suite

**User story:** As a maintainer, I want automated tests that prove SeaLite's protocol and safety invariants, so that future edits can't silently break them.

### Acceptance criteria
**Setup**
2.1 `requirements-dev.txt` SHALL include `-r requirements.txt`, `pytest`, and `hypothesis`.
2.2 Every test that touches SQLite SHALL use an isolated temporary database by patching `client.DB_PATH` and `seed_cache.DB_PATH`. The real `offline_cache.db` SHALL be unchanged after `pytest` runs, with the same content hash.
2.3 Tests SHALL NOT make network calls.

**Verified packs (example-based)**
2.4 Every payload in `seed_cache.MARITIME_PACKS` SHALL satisfy `payload.isascii()`.
2.5 Every payload SHALL end with `\r\n.\r\n`.
2.6 The set of selectors in `MARITIME_PACKS` SHALL equal `client.PRELOADED_PACK_SELECTORS`, with no duplicates and both sizes equal to 15.

**Gopher responses (example-based)**
2.7 `server.route_request()` for `/ping`, `/`, and `/water` SHALL return text that ends with `\r\n.\r\n` and contains no bare `\n` (every line break is `\r\n`).
2.8 For `/` and `/water`, every line except the final `.` SHALL have exactly 4 tab-separated fields. The type character SHALL be one of `i`, `0`, `1`, and the port field SHALL be `7070`.
2.9 Every `0`-type selector in `/water` SHALL be in `client.PRELOADED_PACK_SELECTORS`.

**Property-based (Hypothesis)**
2.10 For arbitrary text (Unicode, punctuation, quotes, and FTS5 operators `AND`, `OR`, `NOT`, `NEAR`, `*`, `"`, `(`, `)`, `:`, `^`), `_extract_keywords()` SHALL return only `[a-z0-9]` tokens of length 2 or more that are not in `STOP_WORDS`. `search_offline_cache()` SHALL NOT raise `sqlite3.OperationalError` or any other exception.
2.11 For random queries built only from tokens outside the verified-pack vocabulary (mixed with operators and Unicode noise), `search_offline_cache()` SHALL return `found=False`, `source_type="none"`, and a payload containing `NO VERIFIED OFFLINE MATCH`.
2.12 For any selector in `PRELOADED_PACK_SELECTORS` and any payload, `save_to_cache()` SHALL leave that verified row's `payload`, `source_type`, and `source_ref` unchanged.
2.13 For any payload whose left-stripped form starts with `ERROR:` or `AI Error:`, `save_to_cache()` SHALL add no row to `cache` or `cache_fts`.
2.14 For any set of saved live entries, `clear_live_cache()` SHALL return the number of live rows removed, leave 0 non-verified rows, and keep all 15 `verified_pack` rows unchanged in both `cache` and `cache_fts`.

**Command**
2.15 `python -m pytest` from the repo root SHALL run the suite.

## Requirement 3: Browser sandbox deployment

**User story:** As a Kiroween judge, I want to try SeaLite in a browser, so that I don't need to install Python.

### Acceptance criteria
3.1 `web_demo.py` SHALL use `textual_serve.server.Server` to serve `client.py`, binding `0.0.0.0` on port `int(os.environ["PORT"])` if `PORT` is set, otherwise 7860.
3.2 The served command SHALL use `sys.executable` and the absolute path of `client.py`, quoted for the shell, because `textual-serve` runs it via `create_subprocess_shell`.
3.3 `web_demo.py` SHALL set `public_url` from the `PUBLIC_URL` environment variable if set, otherwise `http://localhost:<port>`. This keeps the browser's websocket URL valid when bound to `0.0.0.0`.
3.4 Before serving, `web_demo.py` SHALL apply criteria 1.1 to 1.8: seed if missing, refuse to start if the port is busy, start the background server, wait for readiness, and warn about a missing key. It SHALL reuse the launcher's functions rather than duplicate them.
3.5 WHEN `textual-serve` stops (Ctrl+C or SIGTERM) THEN `web_demo.py` SHALL terminate the background server in a `finally` block.
3.6 The `Dockerfile` SHALL use a slim Python 3.11+ base image, install `requirements.txt` plus `textual-serve` with `--no-cache-dir`, run as a non-root user that can write to the app folder, `EXPOSE 7860`, and use exec-form `CMD ["python", "web_demo.py"]`.
3.7 A `.dockerignore` SHALL exclude `key.pem`, `cert.pem`, `offline_cache.db`, `server.log`, `.env`, `__pycache__/`, `.git/`, and `tests/`, so no private key or local cache ends up in the image.
3.8 `GEMINI_API_KEY` SHALL be supplied only at runtime (`docker run -e` or platform secrets), never via `ENV` or `ARG` in the `Dockerfile`.

## Requirement 4: Submission docs

**User story:** As a Kiroween judge, I want clear docs, so that I can understand, run, and assess SeaLite quickly.

### Acceptance criteria
4.1 `LICENSE` SHALL contain the standard MIT license text with `Copyright (c) 2026 Dinesh S`.
4.8 `benchmark.py` SHALL reproduce every number in the README byte table. The README table SHALL be its actual output.

## Requirement 5: Case-insensitive verified-pack protection

5.1 `save_to_cache()` SHALL refuse any selector whose lowercase form matches a preloaded selector.
5.2 The exact-match lookup in `search_offline_cache()` SHALL return the `verified_pack` row whenever one matches case-insensitively.
5.3 `_tls_request()` SHALL serve a verified pack locally for any case variant of a preloaded selector.
4.2 `README.md` SHALL cover:
  - the Resurrection problem statement (reviving Gopher, RFC 1436, for 2G or offline maritime emergencies)
  - an ASCII architecture diagram (client, TLS 1.3 Gopher server, DDGS, Gemini, SQLite FTS5 cache, verified packs)
  - a byte-comparison table covering RFC 1436, ECDSA TLS 1.3, and SQLite FTS5
  - a quick start with `python demo.py`
  - a Docker and browser-demo section
  - how to run `pytest`
  - a safety disclaimer
4.3 Every number in the byte-comparison table SHALL come from a measurement taken in this repo, with the method stated. No estimated or invented figures.
4.4 The README SHALL NOT include any API key or private key material. It SHALL state that AI answers must be verified.
4.5 `.kiro/steering/structure.md` SHALL list `demo.py`, `web_demo.py`, `Dockerfile`, `.dockerignore`, `requirements-dev.txt`, `tests/`, `LICENSE`, `README.md`, and `server.log`.
4.6 `.kiro/steering/tech.md` SHALL add the dev install, `pytest`, `demo.py`, `web_demo.py`, and Docker commands, and SHALL keep the existing Gemini "do not change" note.
4.7 `.gitignore` SHALL add `server.log`.
