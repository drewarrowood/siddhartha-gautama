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
No snapshots fetched yet; submit germane primary sources via `source-intake/1`.
