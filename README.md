# QuranMushafPacks

Offline-ready printed Quran Mushaf page packs with normalized word and ayah coordinate databases for mobile and desktop Quran applications.

## Available Mushaf Packs

| Pack ID | Name | Pages | Lines/Page | Script | Typography / Font | Total Size |
|---|---|---:|---:|---|---|---:|
| `qpc-v4-tajweed` | Madinah 1441H Tajweed (KFGQPC V4) | 604 | 15 | uthmani | QPC V4 Tajweed COLR/CPAL glyph fonts | 107.9 MB |
| `qpc-v1` | Madinah 1405H Classic (KFGQPC V1) | 604 | 15 | uthmani | QPC V1 glyph-code per-page fonts | 39.9 MB |
| `digital-khatt-v2` | Digital Khatt Madinah (15 Lines) | 604 | 15 | uthmani | DigitalKhattV2 OpenType (CFF2) | 45.2 MB |
| `mushaf-qatar` | Mushaf Qatar (15 Lines) | 604 | 15 | uthmani | UthmanicHafs V22 (KFGQPC Hafs) | 35.7 MB |
| `ligature-svg` | Calligraphic Vector Mushaf (Madinah 15L) | 604 | 15 | uthmani | Handcrafted ligature-based vector calligraphy SVGs | 47.9 MB |
| `indopak-15` | IndoPak Qudratullah (15 Lines) | 610 | 15 | indopak | IndoPak Nastaleeq | 36.9 MB |
| `indopak-13-qudratullah` | IndoPak Qudratullah (13 Lines) | 849 | 13 | indopak | IndoPak Nastaleeq | 42.4 MB |
| `indopak-13-taj` | IndoPak Taj Company (13 Lines) | 847 | 13 | indopak | IndoPak Nastaleeq | 42.4 MB |

## Repository Structure

```text
catalog.json
packs/
  <pack-id>/
    manifest.json
    preview.png
    coords.db
    pages-1.zip
    [pages-2.zip ...]
```

### Pack Contents
- **`pages-*.zip`**: Transparent `1080x1768` paletted PNG pages (`p001.png` .. `pNNN.png`), packaged in stored ZIP chunks (< 40 MB each) so the ink renders cleanly over any paper background (yellow, white, sepia).
- **`coords.db`**: SQLite database containing 5 tables (`mushaf_meta`, `pages`, `word_boxes`, `page_ayahs`, `ayah_pages`) with `0..10000` normalized bounding boxes for word-by-word audio follow and verse tap selection.
- **`manifest.json`**: Machine-readable metadata, page dimensions, aspect ratio, file byte sizes, and SHA-256 checksums.
- **`preview.png`**: 540px preview sample rendered on classic Mushaf paper.

## Credits & Licensing

All layout databases, script texts, and Quran typography used to generate these packs originate from [Tarteel QUL (Quranic Universal Library)](https://qul.tarteel.ai/).
