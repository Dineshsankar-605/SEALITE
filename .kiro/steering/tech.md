# Tech Stack

- **Language:** Python 3.10+ (uses `int | None` and `dict[str, ...]` type syntax).
- **No build system.** Runtime dependencies are in `requirements.txt`, and test tools (`pytest`, `hypothesis`) are in `requirements-dev.txt`. `textual-serve` is installed only for the browser demo (by the Dockerfile, or manually). There is no `pyproject.toml` and no linter. Scripts are run directly.
- **OS:** Developed on Windows (PowerShell).

## Libraries
| Package | Import | Used in |
|---|---|---|
| `cryptography` | `cryptography.x509`, `hazmat` | Self-signed TLS cert generation |
| `ddgs` | `from ddgs import DDGS` | Web search (server) |
| `google-genai` | `from google import genai` | Gemini summarization (server) |
| `textual` | `textual.app`, `textual.widgets` | Terminal UI (client) |
| `rich` | `rich.markup.escape` | Markup escaping (client; installed as a `textual` dependency) |

The standard library covers the rest: `socket`, `ssl`, `threading`, `sqlite3` (with the FTS5 extension), and `urllib`.

## Protocol details
- Gopher over TLS 1.3 only (`minimum_version = TLSv1_3`), port **7070**. The server binds `0.0.0.0`, and the client connects to `127.0.0.1` with `server_hostname="localhost"`.
- The client trusts `cert.pem` as its CA file. The server auto-generates an ECDSA P-256 `cert.pem`/`key.pem` if either is missing.
- Requests are a selector plus `\r\n`. Responses end with `\r\n.\r\n`. Menu lines have the form `<type><label>\t<selector>\thost\tport` (type `i` = info, `0` = text, `1` = menu).
- Selectors: `/` (root menu), `/water`, `/ping` (returns `PONG`), and `/ask <query>`. Any other selector is treated as a query.

## Configuration
- `GEMINI_API_KEY` must be set in the server's environment. Never hard-code it, and never put it in the Dockerfile (`ENV`/`ARG`). Pass it at runtime only.
- `web_demo.py` reads `PORT` (default 7860) and `PUBLIC_URL` (default `http://localhost:<PORT>`). `textual-serve` builds the browser websocket URL from `PUBLIC_URL`.
- Gemini models are tried in this order in `fetch_web_and_summarize`: `gemini-3.5-flash-lite`, `gemini-3.8-flash`, `gemini-3.6-flash`. These are the current production API model IDs. **Do not change, rename, reorder, or "correct" them**, even if they look unfamiliar.

## Common commands
```powershell
pip install -r requirements.txt
pip install -r requirements-dev.txt   # adds pytest + hypothesis

$env:GEMINI_API_KEY="..."     # Required for live AI answers
python demo.py                # One command: seed DB if missing, start server (log: server.log), run TUI; Ctrl+Q stops both
python -m pytest              # Protocol + safety tests (isolated temp DBs; real offline_cache.db must stay unchanged)
python benchmark.py --https   # Byte table for README (paste output verbatim; --https needs network)

python seed_cache.py          # Recreate offline_cache.db with the 15 verified packs (deletes the existing DB)
python server.py              # Run TLS Gopher server alone on :7070 (Ctrl+C to stop)
python client.py              # Run SeaLite TUI alone (Ctrl+Q to quit)

pip install textual-serve; python web_demo.py           # Browser demo on :7860
docker build -t sealite .; docker run --rm -p 7860:7860 -e GEMINI_API_KEY sealite
# To regenerate TLS certs: delete cert.pem and key.pem, then restart server.py
```

## Testing rules
- Tests must never touch the real `offline_cache.db`. Use the `fresh_db()` / `readonly_db` fixtures in `tests/conftest.py`.
- In Hypothesis `@given` tests, don't use function-scoped fixtures (`tmp_path`, `monkeypatch`). Use `fresh_db()`, which gives each example its own DB copy.
- No network in tests.
- If a safety property fails, fix the code. Don't loosen the test.

## Conventions
- Use parameterized SQL (`?` placeholders). Open connections with `with sqlite3.connect(DB_PATH)`.
- Compare selectors against verified packs with `client.is_verified_selector()`, which is case-insensitive. Never use a raw `in PRELOADED_PACK_SELECTORS` check.
- The server prints step-tagged logs (`[*]`, `[1/3]`...) with `flush=True`.
- In the client, blocking I/O runs in `@work(thread=True, exclusive=True, group=...)` workers. UI updates go through `self.call_from_thread(...)`. Stale results are discarded via `race_id` / `print_seq` guards.
- Escape user or remote text with `rich.markup.escape` before inserting it into Textual markup.
- The UI uses a green-CRT palette (`#39ff14`, `#e6ffe6`, `#ffe64d` warn, `#ff6b4a` error) defined in the `SeaLiteApp.CSS` string.
