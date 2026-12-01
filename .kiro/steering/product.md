# Product: SeaLite (gopher-kiro)

SeaLite is an ultra-low-bandwidth maritime emergency information system. It targets mariners and coastal users (India focus: IMD, Indian Coast Guard, Bay of Bengal) on 2G or satellite links, or with no connection at all.

## How it works
- A **Gopher-over-TLS 1.3 server** (`server.py`) answers queries by running a DuckDuckGo web search, then asking Google Gemini for a short plain-ASCII summary (480 characters or less, no URLs).
- A **Textual terminal UI client** (`client.py`) sends Gopher selectors to the server. It caches responses in SQLite and falls back to a local FTS5 cache when offline.
- **Verified offline packs** are 15 curated, source-cited survival guides (IMO, SOLAS, COLREGs, USCG, ICG, AHA, WHO, Red Cross) loaded by `seed_cache.py`.
- A **demo race mode** (F4) compares SeaLite's payload size and speed against a normal HTTPS page at simulated link speeds (Wi-Fi, 40k, 9.6k, 2.4k, offline).

## Safety principles (do not weaken)
- Never guess on life-safety content. Weak or unrelated offline matches must return the "NO VERIFIED OFFLINE MATCH" message with VHF Ch 16 and ICG 1554 contacts.
- Verified packs (`source_type = 'verified_pack'`) are never overwritten by live AI output. They are served locally even when online.
- Live and cached AI answers are labelled "VERIFY" and carry safety notices.
- Server responses stay small, plain ASCII, and free of links. Payload size is a core feature.
