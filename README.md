# Ninolex-GH

> The open Ghanaian pronunciation dictionary for TTS, LLMs, and AI systems.

[![CI](https://github.com/iamnortey/ninolex-gh/actions/workflows/ci.yml/badge.svg)](https://github.com/iamnortey/ninolex-gh/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.x-blue)
![IPA](https://img.shields.io/badge/phonetics-IPA-green)
![W3C PLS](https://img.shields.io/badge/export-W3C%20PLS-orange)
![License](https://img.shields.io/badge/license-MIT-blue)

**Machine-readable** · **TTS-ready** · **LLM-friendly** · **Country-scalable**

---

## What it does

Ninolex-GH provides IPA-based phonetic transcriptions for **Ghanaian English and Ghanaian proper nouns** — names, places, foods, institutions, and public figures that text-to-speech engines consistently mispronounce.

Upload the PLS export to your TTS engine. Integrate the JSON into your AI pipeline. Get Ghanaian pronunciation right.

### Sample entries

```csv
grapheme,phoneme,category,notes
WASSCE,ˈwasi,exam,West African Senior School Certificate Examination
BECE,ˈbiːsiː,exam,Basic Education Certificate Examination
waakye,ˈwa.tʃe,food,Ghanaian rice and beans dish
dumsor,ˈdum.sɔ,slang,Power outages
```

Each entry has a grapheme, IPA phoneme, category, optional alias, and a contextual note. Domain-specific CSVs under `data/` are merged into a unified dictionary by the build pipeline.

---

## Who it's for

- **TTS developers** — upload the PLS file to ElevenLabs, AWS Polly, or any W3C PLS-compatible engine
- **AI/ML engineers** — use JSON/CSV data to improve pronunciation in language models
- **Educational app builders** — add correct Ghanaian phonetics to language learning tools
- **Ghana-focused products** — any application that needs to speak or process Ghanaian names properly

---

## Quick Start — TTS

```bash
git clone https://github.com/iamnortey/ninolex-gh.git
cd ninolex-gh
python3 build/build_dictionary.py
python3 build/generate_pls.py
```

Upload `exports/ninolex_gh_core.pls` to your TTS engine as a pronunciation dictionary.

---

## Quick Start — Developers

### Git submodule

```bash
git submodule add https://github.com/iamnortey/ninolex-gh.git external/ninolex-gh
```

### JavaScript / TypeScript

```javascript
import dictionary from "./external/ninolex-gh/dist/dictionary/ninolex_gh_dictionary.json";

console.log(dictionary.length, "entries in Ninolex-GH");
console.log(dictionary[0].grapheme, "→", dictionary[0].phoneme);
```

### Python

```python
import json
from pathlib import Path

path = Path("external/ninolex-gh/dist/dictionary/ninolex_gh_dictionary.json")
data = json.loads(path.read_text(encoding="utf-8"))
print(len(data), "entries loaded from Ninolex-GH")
```

---

## Output Formats

| Format | Path | Use Case |
|--------|------|----------|
| **CSV** | `dist/dictionary/ninolex_gh_dictionary.csv` | Spreadsheets, data pipelines |
| **JSON** | `dist/dictionary/ninolex_gh_dictionary.json` | APIs, applications, ML pipelines |
| **PLS** | `exports/ninolex_gh_core.pls` | TTS engines (ElevenLabs, AWS Polly) |

---

## Pronunciation Key

Ninolex-GH uses a practical subset of IPA for Ghanaian English:

| Symbol | Meaning | Example |
|--------|---------|---------|
| `ɛ` | Open-mid front vowel | "bed" |
| `ɔ` | Open-mid back rounded vowel | Common in Ghanaian English |
| `ŋ` | Velar nasal | "sing" |
| `ʃ` | Voiceless postalveolar fricative | "ship" |
| `tʃ` | Voiceless postalveolar affricate | "church" |
| `dʒ` | Voiced postalveolar affricate | "judge" |
| `ˈ` | Primary stress marker | Before the stressed syllable |

Full symbol reference: [IPA_GUIDE.md](IPA_GUIDE.md)

---

## Data Coverage

| Domain | Source | Contents |
|--------|--------|----------|
| Core terms | `data/core/core_terms.csv` | Exams, institutions, foods, slang |
| Regions | `data/places/regions.csv` | All 16 regions |
| Towns | `data/places/towns.csv` | Capitals and major towns |
| Constituencies | `data/places/constituencies.csv` | Electoral constituencies |
| Public figures | `data/people/public_figures.csv` | Presidents, Big Six, judges, footballers |
| Complex names | `data/people/complex_names.csv` | Names often mispronounced by TTS |
| Football clubs | `data/sports/football_clubs.csv` | Ghana Premier League |
| Education | `data/education/shs.csv` | Secondary schools and universities |

---

## Project Structure

```
data/           # Domain-specific CSV sources (what contributors edit)
build/          # Build scripts — merge, compile, export
dist/           # Generated unified dictionary (CSV + JSON)
exports/        # Generated PLS for TTS engines
tests/          # IPA validation
```

**Contributors** edit domain CSVs under `data/`.
**Consumers** use the unified outputs in `dist/` and `exports/`.

### Build Commands

```bash
python3 build/build_dictionary.py   # Merge domain CSVs → unified dictionary
python3 build/generate_json.py      # Dictionary → JSON export
python3 build/generate_pls.py       # Dictionary → PLS export for TTS
```

### Validate

```bash
python3 tests/validate_ipa.py       # Verify all phonemes use approved IPA characters
```

---

## Design Principles

- **LLM-friendly** — easy to consume from AI/ML pipelines
- **TTS-friendly** — exportable to W3C PLS for speech engines
- **Country-scalable** — designed for future variants (`Ninolex-NG`, `Ninolex-KE`, etc.)

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on proposing changes and working with IPA.

## Roadmap

See [ROADMAP.md](ROADMAP.md) for planned coverage expansion.

## License

MIT — see [LICENSE](LICENSE)
