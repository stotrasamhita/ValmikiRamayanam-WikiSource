# ValmikiRamayanam-WikiSource

**Retired (December 2026).** This repository was `ValmikiRamayanam`. It is kept for reference and is no longer
corrected. The text in use is the Gita Press one:
[ValmikiRamayanam-GitaPress](https://github.com/stotrasamhita/ValmikiRamayanam-GitaPress).

Valmiki Ramayanam PDFs generated from TeX.

## Where the text comes from

- The JSON files in `src/data` were taken from The Sanskrit Channel's
  [data](https://github.com/shubhattin/thesanskritchannel_projects/tree/main/data/1.%20ramayanam/text_data), which
  comes from the Rāmāyaṇa on Sanskrit Wikisource. Neither says which printed edition it follows.
- Ayodhyākāṇḍa, sargas 48 to 88, is the text of valmikiramayan.net, with many words split apart and the sandhi
  undone.
- The sarga titles are from the same source; the Gita Press text has none.
- Changes made here: nasals set to the class nasal, spacing, a few avagrahas, and a few single letters.

A comparison with the Gita Press text in December 2026 found 325 likely slips that were **not** corrected here. They
are the `slip` rows of `proofreading/round-VR1.json` in ValmikiRamayanam-GitaPress.

## Generating TeX files

The repository contains a helper script that converts the JSON sources in
`src/data` into TeX files.  The script searches the data directory recursively
and mirrors the LaTeX folder structure (`TeX/1-BalaKanda`,
`TeX/2-AyodhyaKanda`, …).  Each shloka is rendered with the matching macro –
`\onelineshloka`, `\twolineshloka`, or `\threelineshloka` – and the closing
line is annotated with the corresponding Kanda/Sarga/Shloka number comment.

```bash
python src/generate_tex.py --verbose
```

The script accepts a few useful flags:

* `--data-dir`: location of the JSON source files (defaults to `src/data`).
* `--output-dir`: directory where the TeX files are written (defaults to `TeX`).
* `--map-file`: path to `ramayana_map.json` that stores chapter titles.
* `--overwrite`: regenerate TeX files even if they already exist.

The map file is optional; when present the generated TeX file starts with a
`\chapter{…}` heading populated with the chapter title.
