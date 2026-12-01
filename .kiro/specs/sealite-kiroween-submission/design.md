# Design: SeaLite Kiroween Submission

## Overview

The plan adds launch, test, deploy, and docs layers around the existing `server.py`, `client.py`, and `seed_cache.py`.
- **Existing code:** behaviour stays the same. `server.py` gets no changes at all, so the Gemini model IDs are untouched (GC-2).
- **Process lifecycle:** one module, `demo.py`, holds the start-and-stop logic. `web_demo.py` imports it, so the logic is written once.
- **Tests:** they import the real modules and patch `DB_PATH`, so no production code changes are needed to test.

## Architecture

```
python demo.py                                  python web_demo.py  (Docker CMD)
  |                                               |
  | ensure_seeded()  -> seed_cache.seed_database()   (only if DB missing)
  | check_port_free(7070)
  | start_server()   -> Popen(sys.executable server.py) > server.log
  | wait_until_ready() : cert.pem exists AND TCP 127.0.0.1:7070 accepts
  |                                               |
  | subprocess.call(client.py)  (foreground TUI)  | textual_serve.Server("<py> client.py",
  |                                               |   host=0.0.0.0, port=$PORT|7860,
  |                                               |   public_url=$PUBLIC_URL|http://localhost:port)
  |                                               |   -> one client.py per browser session
  | finally: stop_server()  terminate -> wait 5s -> kill
```

The runtime data flow is unchanged: client.py → TLS 1.3 Gopher on :7070 → server.py → DDGS + Gemini. Offline, the client uses SQLite FTS5 (`offline_cache.db`).

## Components

### `demo.py` (launcher and shared lifecycle module)

| Name | Purpose |
|---|---|
| `ROOT = Path(__file__).resolve().parent` | All paths are anchored here. `main()` calls `os.chdir(ROOT)` first, because `seed_cache.DB_PATH`, `server.py`, and `client.py` use relative paths. |
| `SERVER_HOST = "127.0.0.1"`, `SERVER_PORT = 7070`, `STARTUP_TIMEOUT_SEC = 15.0`, `STOP_TIMEOUT_SEC = 5.0` | Constants. The port is duplicated deliberately: importing `client` would load Textual into the launcher. It is added to the "keep in sync" list in `structure.md`. |
| `class ServerStartupError(RuntimeError)` | Carries a message for the user. |
| `ensure_seeded() -> bool` | If `ROOT/"offline_cache.db"` is missing, imports `seed_cache`, calls `seed_database()`, and returns True. Never reseeds an existing DB (1.2). |
| `port_accepts(host, port, timeout=0.5) -> bool` | `socket.create_connection` probe. Closing right away is harmless: the server's TLS handshake fails, and `handle_client` swallows it. |
| `check_port_free()` | Raises `ServerStartupError("Port 7070 is already in use. Stop the other SeaLite server first.")` (1.4). |
| `warn_if_no_api_key()` | Prints a warning if `GEMINI_API_KEY` is unset. Never prints the value (1.8, GC-3). |
| `start_server(log_file) -> Popen` | `Popen([sys.executable, str(ROOT/"server.py")], cwd=ROOT, stdin=DEVNULL, stdout=log_file, stderr=STDOUT, env={**os.environ, "PYTHONUNBUFFERED": "1"})`. Uses `creationflags=CREATE_NEW_PROCESS_GROUP` on Windows and `start_new_session=True` on POSIX, so console Ctrl+C reaches only the foreground client and the `finally` block owns server shutdown. |
| `wait_until_ready(proc, timeout)` | Polls every 0.2 s. If `proc.poll() is not None`, raises "server exited early (code N), see server.log". When `cert.pem` exists and `port_accepts` succeeds, returns. On timeout, raises "not ready within 15 s, see server.log". |
| `stop_server(proc)` | If the server is alive: `terminate()`, then `wait(5)`. On `TimeoutExpired`: `kill()`, then `wait()`. Safe to call twice. |
| `main() -> int` | The flow above. `client.py` runs via `subprocess.call([sys.executable, str(ROOT/"client.py")], cwd=ROOT)`. `KeyboardInterrupt` → 130. `ServerStartupError` → print to stderr, return 1. Always runs `stop_server` and closes the log in `finally`. `if __name__ == "__main__": sys.exit(main())`. |

`server.log` is opened in `"w"` mode on each run. It holds the server's own step logs (queries and summaries) and never the API key.

### `web_demo.py`

- Imports `ROOT, ensure_seeded, check_port_free, warn_if_no_api_key, start_server, wait_until_ready, stop_server` from `demo`.
- Port: `int(os.environ.get("PORT", "7860"))`. A non-integer value exits with a clear error.
- Command string: `textual-serve` runs it with `asyncio.create_subprocess_shell`, and paths can contain spaces (for example `C:\Users\DINESH S\...`). So the string is built with `shlex.join([sys.executable, str(ROOT/"client.py")])` on POSIX and `subprocess.list2cmdline(...)` on Windows.
- `public_url`: `textual-serve` derives the browser websocket URL from `public_url`, and its default with host `0.0.0.0` is `ws://0.0.0.0:7860`, which browsers can't reach. So the value is `os.environ.get("PUBLIC_URL") or f"http://localhost:{port}"`. If a host serves over HTTPS, `PUBLIC_URL=https://...` makes the client use `wss://`.
- `Server(command, host="0.0.0.0", port=port, title="SeaLite", public_url=public_url).serve()` runs inside `try/finally: stop_server(proc)`. `textual-serve` turns SIGTERM and SIGINT into a graceful exit, so `docker stop` reaches the `finally` block.
- `textual-serve` is installed by the Dockerfile and documented as an optional local install. It is not added to `requirements.txt`, as the user asked. The Docker/Linux path is the supported target. `textual-serve` on native Windows is best-effort.

### `Dockerfile` and `.dockerignore`

```dockerfile
FROM python:3.12-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 PORT=7860
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt textual-serve
COPY . .
RUN useradd --create-home --uid 1000 sealite && chown -R sealite:sealite /app
USER sealite
EXPOSE 7860
CMD ["python", "web_demo.py"]
```
- UID 1000 matches common sandbox hosts such as Hugging Face Spaces, whose default port is 7860.
- `/app` must be writable, because the server creates `cert.pem`/`key.pem` and the launcher creates `offline_cache.db` and `server.log` at runtime.
- Port 7070 stays internal and is not exposed.
- `.dockerignore` lists `key.pem cert.pem offline_cache.db server.log .env __pycache__/ *.pyc .git/ tests/ .kiro/`. `.kiro/` is excluded from the image only; it stays in git.
- Each container generates its own key pair, and no secrets are baked in (3.7, 3.8).

### Tests: `tests/conftest.py`, `tests/test_protocol.py`

**Imports.** The tests import `client`, `server`, and `seed_cache` from the repo root. A `pyproject.toml` with `[tool.pytest.ini_options] pythonpath = ["."]` and `testpaths = ["tests"]` would make that work, but it adds a file. Instead, `tests/conftest.py` does `sys.path.insert(0, str(ROOT))`, and `python -m pytest` from the root also puts the root on `sys.path`.

**DB isolation (2.2).**
- `_guard_real_db` (session, autouse) hashes the real `offline_cache.db` if it exists. It points `client.DB_PATH` and `seed_cache.DB_PATH` at a throwaway path for the whole session, so a test that forgets isolation can't touch the real DB. At teardown it asserts the hash is unchanged.
- `seeded_template` (session) is built with `tmp_path_factory`. It runs `seed_database()` and `client.init_cache()` on a temp file once.
- `fresh_db()` is a context manager used inside Hypothesis test bodies. It copies the template to a new file under `tmp_path_factory.mktemp()` and patches `client.DB_PATH` with `pytest.MonkeyPatch.context()`.
- Hypothesis rejects function-scoped fixtures such as `tmp_path` and `monkeypatch` in `@given` tests (`HealthCheck.function_scoped_fixture`), because they aren't reset between examples. Using `tmp_path_factory` plus `MonkeyPatch.context()` per example gives each example a clean DB without suppressing the health check.
- Read-only properties (2.10, 2.11) share one module-scoped patched DB to stay fast.

**Hypothesis settings.** A registered profile uses `max_examples=200` and `deadline=None`. `deadline=None` avoids flaky timing on OneDrive-synced folders and Windows file locks.

**Strategies.**
- `FTS_NOISE = ["AND", "OR", "NOT", "NEAR", "NEAR(", "*", '"', "'", "(", ")", ":", "^", "-", "+", "/ask", ";", "--", "%", "\\", "\x00"]`
- `hostile_text = st.lists(st.one_of(st.text(), st.sampled_from(FTS_NOISE), st.sampled_from(sorted(HIGH_SIGNAL_TERMS))), max_size=12).map(" ".join)`. Covers Unicode, operators, and real domain words (2.10).
- `PACK_VOCAB` = every `[a-z0-9]+` token from the lowercased selectors and payloads, plus `HIGH_SIGNAL_TERMS`. This matches how FTS5's default `unicode61` tokenizer splits ASCII text.
- `unrelated_token = st.text(alphabet=ascii_lowercase+digits, min_size=2, max_size=12).filter(lambda t: t not in PACK_VOCAB)`
- `unrelated_query`: lists of `unrelated_token`s interleaved with `FTS_NOISE` and non-ASCII Unicode, optionally prefixed with `/ask `.
- Why the queries must be built this way (2.11): plain random text often contains real pack tokens such as `ors`, `sos`, `mob`, `10`, or `30`. Those are legitimate matches under the current scoring rule, not false positives, so the property is stated over vocabulary-disjoint queries.

## Correctness properties

| ID | Property | Req |
|---|---|---|
| P1 | ∀ text: `_extract_keywords(text)` ⊆ `[a-z0-9]{2,}` \ `STOP_WORDS`, and `search_offline_cache(text)` returns a 4-tuple without raising | 2.10 |
| P2 | ∀ vocabulary-disjoint query q: `search_offline_cache(q)` = (msg ∋ "NO VERIFIED OFFLINE MATCH", False, "", "none") | 2.11 |
| P3 | ∀ s ∈ PRELOADED, ∀ payload: verified row for s is byte-identical after `save_to_cache(s, payload)` | 2.12 |
| P4 | ∀ payload with `lstrip()` starting with `ERROR:` or `AI Error:`, ∀ selector: row counts of `cache` and `cache_fts` are unchanged | 2.13 |
| P5 | ∀ lists of live (selector, payload): after saving all, `clear_live_cache()` returns the live count, 0 live rows remain, and the 15 verified rows and their FTS rows are unchanged | 2.14 |

Live selectors in P3 to P5 are generated as `"/ask " + text`, filtered to exclude the preloaded selectors. Payloads are generated to exclude error prefixes where the property needs a successful save.

## Error handling

| Condition | Behaviour |
|---|---|
| Port 7070 busy before launch | Exit 1: "Port 7070 is already in use…" |
| Server exits during startup (missing dependency, bind error) | Exit 1: "server exited early (code N), see server.log" |
| Not ready within 15 s | Server is stopped. Exit 1: "not ready within 15 s, see server.log" |
| `GEMINI_API_KEY` missing | Warning only. Offline verified packs still work. The server returns `ERROR:`, which the client now refuses to cache. |
| Ctrl+C in the launcher | Exit 130. The server is stopped. |
| Invalid `PORT` value | Exit 1 with a clear message |

## Docs

- **`README.md`** sections: Problem (Resurrection), How it works (ASCII diagram), Bytes on the wire (table), Quick start, Browser demo / Docker, Tests, Safety, License.
- **Byte table method (4.3).** Values are measured once, and each row states how:
  - RFC 1436 root menu and request: `len(server.ROOT_MENU.encode())` and the request selector plus `\r\n`.
  - Verified pack payloads: min, max, and total over `MARITIME_PACKS`.
  - TLS 1.3 handshake bytes: an in-memory `ssl.MemoryBIO` handshake that counts bytes both ways. It is run with the generated ECDSA P-256 cert and, for comparison, a throwaway in-memory RSA-2048 cert.
  - HTTPS comparison: headers plus HTML from the same Wikipedia search URL that `client.py`'s demo race uses. This needs the network, and the measurement date is recorded.
  - SQLite FTS5 offline lookup: 0 network bytes. The `offline_cache.db` file size is listed.
  - 2G GSM transfer time: bytes × 8 / 9600.
- **Public-demo caveats** in the README: a public deployment spends the host's Gemini quota, and all sessions share one cache, so "Clear Live Cache" affects every visitor.

## Benchmark script: `benchmark.py` (approved)

- Reproducible and offline by default. It prints a Markdown table, which is pasted verbatim into the README.
- Measures:
  - Gopher request and root-menu bytes
  - verified pack payload bytes (min, max, total)
  - TLS 1.3 handshake bytes for ECDSA P-256 and RSA-2048. Uses in-memory `ssl.MemoryBIO` and throwaway certs, so the real `cert.pem` is never touched.
  - the `offline_cache.db` file size, and FTS5 lookup network bytes (0)
- `--https` adds a live fetch of the Wikipedia search page that the client's demo race uses (headers plus HTML).
- Each row includes the 2G GSM transfer time at 9.6 kbps.

## Case-variant hardening (approved, task 6)

`save_to_cache()` checks `selector in PRELOADED_PACK_SELECTORS` case-sensitively. Meanwhile, `search_offline_cache()`'s exact-match step uses `LOWER(selector) = LOWER(?)` with no `ORDER BY`. A live row saved under a case variant, such as `/ask MAYDAY pan-pan securite vhf radio procedure`, can then sit next to the verified row. For a preloaded selector, `_tls_request()` labels whatever the exact match returns as `"verified_pack"`. Today SQLite's scan order makes the verified row win, but nothing guarantees it, so an unverified AI answer could be shown as VERIFIED.

Proposed fix:
- compare `selector.lower()` against a lowercased preloaded set in `save_to_cache()`
- add `ORDER BY (source_type = 'verified_pack') DESC` to the exact-match query
- add property P6: "after saving any case variant of a preloaded selector, the exact lookup returns the verified row"

This strengthens GC-1.

## Resolved decisions
1. `LICENSE` copyright line: `Copyright (c) 2026 Dinesh S`.
2. Task 6 is included: mixed-case selectors must not bypass or overwrite verified packs.
3. Byte numbers come from `benchmark.py`, and its real output is pasted into the README.
