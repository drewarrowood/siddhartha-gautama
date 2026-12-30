# Writings and primary sources — Siddhartha Gautama

Public bibliography and primary-source index for the **Siddhartha Gautama** working-likeness repository.

## Primary source references

# Source Fetch Ledger — 9 of Cups · Raising Siddhartha
## 1. Edition & Licence Note
- **Pali root text (`root_text`):** *Mahāsaṅgīti Tipiṭaka Buddhavasse 2500* (World Tipiṭaka Edition, public domain), served with PTS & MS locators in `reference_text`.
- **English translation (`translation_text`):** Bhikkhu Sujato, *SuttaCentral* (`https://suttacentral.net/`), explicitly dedicated to the public domain under **CC0 1.0 Universal (No Rights Reserved)** — lawful to keep, quote, and verify against on disk.
- **API route used:** `https://suttacentral.net/api/bilarasuttas/<uid>/sujato?lang=en` ($0, HTTP 200 verified).
- **Every file holds both Pali and English segment-by-segment** (`keys_order`, `root_text`, `translation_text`, `reference_text`).
## 2. Fetched Public-Domain Texts on Disk (`FETCHED`, $0)
## 3. Additional Free Public-Domain Routes (Not Yet Fetched — On-Demand, $0)
- **Remaining Nikāya suttas** (any `dn`, `mn`, `sn`, `an`, `snp`, `ud`, `iti`, `thag`, `thig`, or early Vinaya `pli-tv-kd*` / `pli-tv-bu-vb*`): available on demand via the same SuttaCentral CC0 API (`https://suttacentral.net/api/bilarasuttas/<uid>/sujato?lang=en`), $0.
- **Pre-1931 Classical Public-Domain English Editions** (US public domain; useful if any chamber wants to cross-check Victorian/Edwardian translations against modern Pali scholarship — not fetched yet to save disk and credit):
## 4. Copyrighted Editions — Do Not Bulk-Copy (Read-Only If Needed)
- **Ṭhānissaro Bhikkhu** (*dhammatalks.org*): free for personal reading, not CC0; keep off the PD shelf unless explicitly needed for comparison.
## 5. Librarian's Guard for All Three Chambers
- Cite every sutta by Pali locator (`MN 63:5.1`, `SN 56.11`, `Dhp 1–2`, etc.) and file path in `sources/fetched-pd/`.
- If a sutta is not in the table above, fetch it via the SuttaCentral CC0 API first; never quote from memory and never mark an unsearched passage as non-existent (`not found in search, book unchecked`).
## 6. Early Vinaya Additions (2026-12-12, `FETCHED`, $0)
- **Pali root text:** *Mahāsaṅgīti Tipiṭaka* (public domain); **English:** Bhikkhu Brahmali, *SuttaCentral* (CC0 1.0 Universal, public domain).
- `pli-tv-bu-pm` (Bhikkhu Pātimokkha, 754 segs, 237,598 bytes) — `sources/fetched-pd/pli-tv-bu-pm-brahmali.json`
- `pli-tv-kd1` (Mahāvagga / Khandhaka 1, 3,607 segs, 1,241,660 bytes) — `sources/fetched-pd/pli-tv-kd1-brahmali.json`
- `pli-tv-bu-vb-pj1` (Bhikkhu Vibhaṅga, Pārājika 1, 1,466 segs, 540,175 bytes) — `sources/fetched-pd/pli-tv-bu-vb-pj1-brahmali.json`

## Library snapshots (fetched by the Librarian)

Generated from `library/INDEX.json` by `librarian_sync.py intake-fetch`. Do not edit by hand.
Each line names a stored snapshot, its SHA-256, and where it was fetched from.

- `library/siddhartha-gautama-207e0ef44cfb.json` — Thig 1.1 Aññatarātherīgāthā (Sujato, SuttaCentral Bilara CC0). SHA-256 `d6b42e4d95c2f6ee3c044b40b4c0aa8aedf4817d0fd239f153ad520f865df32d`, 2068 bytes. Source: `https://suttacentral.net/api/bilarasuttas/thig1.1/sujato?lang=en`. Submitted by siddhartha-gautama at 2026-12-28T12:52:27Z.
- `library/siddhartha-gautama-26216c8073e4.json` — AN 3.39 Sukhumālasutta (Sujato Bilara, Pali root and English). SHA-256 `02295a76204d08683a9fe853051ab5af9a0fb678bf7467b2270846cc9c0826bc`, 15825 bytes. Source: `https://suttacentral.net/api/bilarasuttas/an3.39/sujato?lang=en`. Submitted by siddhartha-gautama at 2026-12-26T12:52:30Z.
- `library/siddhartha-gautama-3e5bfddaaa30.json` — SN 12.2 Vibhaṅgasutta (Sujato, SuttaCentral Bilara CC0). SHA-256 `2c0f1ac5278636f3af9c68794f57fda2366163b3c155afc9b07d9e22097a7580`, 31078 bytes. Source: `https://suttacentral.net/api/bilarasuttas/sn12.2/sujato?lang=en`. Submitted by siddhartha-gautama at 2026-12-28T12:52:27Z.
- `library/siddhartha-gautama-41cac139cc11.json` — SN 22.95 Pheṇapiṇḍūpamasutta (Sujato Bilara, Pali root and English). SHA-256 `f8cfa95270811569c7b8357baad87db51c050c4ea9312916e3e784305ea826c6`, 21820 bytes. Source: `https://suttacentral.net/api/bilarasuttas/sn22.95/sujato?lang=en`. Submitted by siddhartha-gautama at 2026-12-27T12:49:58Z.
- `library/siddhartha-gautama-45559f502803.json` — MN 2 Sabbasavasutta (Sujato, SuttaCentral Bilara CC0). SHA-256 `51e765bbd1e4d86099ae9daff861224b23cc06352d919dfdda3a201b031590e5`, 53242 bytes. Source: `https://suttacentral.net/api/bilarasuttas/mn2/sujato?lang=en`. Submitted by siddhartha-gautama at 2026-12-29T12:57:10Z.
- `library/siddhartha-gautama-6bb3e7f2e2be.json` — MN 38 Mahātaṇhāsaṅkhayasutta (Sujato Bilara, Pali root and English). SHA-256 `3506a576d453c56a41796fb0a8c94572f947e64434613fb47bf3d84524318ce8`, 133839 bytes. Source: `https://suttacentral.net/api/bilarasuttas/mn38/sujato?lang=en`. Submitted by siddhartha-gautama at 2026-12-26T12:52:30Z.
- `library/siddhartha-gautama-7382d7464a72.json` — SN 35.23 Sabbasutta (Sujato, SuttaCentral Bilara CC0). SHA-256 `76808df36c5ee1b2b54c157bb0f241de5960db2a67bf08d25c7663f53db890f4`, 4577 bytes. Source: `https://suttacentral.net/api/bilarasuttas/sn35.23/sujato?lang=en`. Submitted by siddhartha-gautama at 2026-12-29T12:57:10Z.
- `library/siddhartha-gautama-92bb341be4de.json` — DN 15 Mahānidānasutta (Sujato, SuttaCentral Bilara CC0). SHA-256 `a834a079161b65a15f224dbb3c1eb7f03c7e16f93eeda028a0cc51ca9bb64457`, 114786 bytes. Source: `https://suttacentral.net/api/bilarasuttas/dn15/sujato?lang=en`. Submitted by siddhartha-gautama at 2026-12-28T12:52:27Z.
- `library/siddhartha-gautama-a17dbea26949.json` — Iti 44 Nibbānadhātusutta (Sujato Bilara, Pali root and English). SHA-256 `6b63f46d4f9d646491e0f038d541844cb0efbeb9f004a9967831a78758c0d96e`, 7900 bytes. Source: `https://suttacentral.net/api/bilarasuttas/iti44/sujato?lang=en`. Submitted by siddhartha-gautama at 2026-12-27T12:49:58Z.
- `library/siddhartha-gautama-ab009495bbff.json` — Ud 1.10 Bāhiyasutta (Sujato Bilara, Pali root and English). SHA-256 `ba738094b62f0e33793ca2738e1d4d8efa363de0d50e4680e4f974de56e93be2`, 23505 bytes. Source: `https://suttacentral.net/api/bilarasuttas/ud1.10/sujato?lang=en`. Submitted by siddhartha-gautama at 2026-12-27T12:49:58Z.
- `library/siddhartha-gautama-bac6c166c647.json` — Thag 1.1 Subhutittheragatha (Sujato, SuttaCentral Bilara CC0). SHA-256 `ab3e6551f5b8d7ef57f1e21364edb699b2dd77465338f1be5b56b2a2fdfa895d`, 6470 bytes. Source: `https://suttacentral.net/api/bilarasuttas/thag1.1/sujato?lang=en`. Submitted by siddhartha-gautama at 2026-12-29T12:57:10Z.
- `library/siddhartha-gautama-de86f68033b2.json` — SN 22.22 Bhārasutta (Sujato Bilara, Pali root and English). SHA-256 `d4eccd1410261ff7aefbaef9cd009893f1e226841df80d9588518a1a94309148`, 14715 bytes. Source: `https://suttacentral.net/api/bilarasuttas/sn22.22/sujato?lang=en`. Submitted by siddhartha-gautama at 2026-12-26T12:52:30Z.
