# ION Studio

**Infor OS integration workspace for BOD · JSON · ION**

Single-file browser studio for building, testing, and packaging Infor OS / ION mappings — outbound BOD→JSON, inbound JSON→BOD, B2B BOD↔BOD, JSON→JSON, schema export, XSLT/Python helpers, and ION Pulse email templates.

Powered by [BODtoJSON](https://github.com/thekakodkar/BODtoJSON) (v3.0.0+).

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![BODtoJSON](https://img.shields.io/badge/BODtoJSON-3.0.0-0ea5e9.svg)
![Infor OS](https://img.shields.io/badge/Infor%20OS-ION-6366f1.svg)

---

## What it is

ION Studio is a **zero-install HTML application**. Open the file in a modern browser — no server, no build step, no accounts.

It is built for integration specialists working with:

- **OAGIS BOD** XML (Sync / Process / Get, …)
- **Swagger / OpenAPI** field discovery
- **Infor ION** Python scripting (`input_var` / `output_var`)
- **JSON ↔ JSON** reshape between systems
- **Data Catalog** schema packages and **Pulse** notification templates

---

## Quick start

1. Download [`ION_Studio_InforOS_v1.0.html`](./ION_Studio_InforOS_v1.0.html)
2. Open it in Chrome, Edge, or Firefox
3. Load a BOD sample and/or Swagger definition in the sidebar
4. Map fields, generate Python or XSLT, simulate, export

> Tip: works fully offline after the first load (JSZip is loaded from CDN when online).

---

## Features

| Area | Capabilities |
|------|----------------|
| **Outbound mapper** | BOD → target JSON, merge/conditional rules, omit-if-empty, array repeats |
| **JSON → JSON** | Source + target JSON files, auto-match by name, generates `json_to_json` (BODtoJSON 3.0) or stdlib-only ION script |
| **Inbound** | JSON → BOD rebuild helpers |
| **B2B** | BOD ↔ BOD mapping |
| **Schema** | Infer / edit JSON schema, one-click package export |
| **Python / XSLT** | ION-ready scripts with BODtoJSON attribution headers |
| **Pulse** | Email template designer with Infor-style assets |
| **History** | Local mapping history (browser `localStorage`) with smart re-map |

### BODtoJSON alignment

Generated ION scripts target **BODtoJSON 3.0.0+**:

```python
from BODtoJSON import json_to_json
output_var = json_to_json(input_var, RULES, as_json=True)
```

Also supports `bod_to_json`, attribute-predicate paths from **v2.8.0** (e.g. `UserArea_Property[@name=Receipt Number]_NameValue`), and a **stdlib-only** fallback when the library is not installed on the ION agent.

Install the library where scripts run:

```bash
pip install BODtoJSON==3.0.0
```

Docs: [https://thekakodkar.github.io/BODtoJSON/](https://thekakodkar.github.io/BODtoJSON/)

---

## Requirements

- Modern desktop browser (Chromium or Firefox recommended)
- Optional network access once for [JSZip](https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js) (ZIP export)
- No Python runtime required **inside the studio** — Python is only needed on the ION side for generated scripts

---

## Privacy

- Mapping history and UI state stay in **your browser** (`localStorage`)
- BOD/Swagger/JSON content is processed **locally** — nothing is uploaded to a backend by the studio itself
- Right-click context menu is disabled by design for a kiosk-style workspace

---

## File layout

```text
ION_Studio_InforOS_v1.0.html   # the application (open in browser)
README.md                      # this file
LICENSE                        # MIT
```

---

## Version

| Item | Value |
|------|--------|
| Studio | 1.0 (Infor OS / ION edition) |
| Target library | BODtoJSON **3.0.0** |
| License | MIT |

---

## License

MIT License

Copyright (c) 2026

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

---

## Related

- **BODtoJSON** — [GitHub](https://github.com/thekakodkar/BODtoJSON) · [PyPI](https://pypi.org/project/BODtoJSON/) · [Docs](https://thekakodkar.github.io/BODtoJSON/)
- **Infor OS / ION** — enterprise integration platform this studio targets

---

*ION Studio is an independent community tool for Infor OS / ION integration work. It is not an official Infor product.*
