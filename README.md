# Zotero Citation Counts Manager (Zotero 7, 8, 9 & 10)

[![Download Zotero 10 Plugin (.xpi)](https://img.shields.io/badge/%E2%AC%87_Download_Plugin_(.xpi)-v2.4.2_(Zotero_7--10)-CC2936?style=for-the-badge&logo=zotero&logoColor=white)](https://github.com/karwanoa/ZoteroCitationCountsManager/releases/download/v2.4.2/zoterocitationcountsmanager-2.4.2-zotero10.xpi)
[![View Latest Release](https://img.shields.io/badge/GitHub_Release-v2.4.2-0F172A?style=for-the-badge&logo=github&logoColor=white)](https://github.com/karwanoa/ZoteroCitationCountsManager/releases/tag/v2.4.2)
[![License: MPL 2.0](https://img.shields.io/badge/License-MPL_2.0-2563EB?style=for-the-badge)](https://github.com/karwanoa/ZoteroCitationCountsManager/blob/main/LICENSE)

An add-on for [Zotero](https://www.zotero.org) (7.0 – 10.*) that automatically or manually fetches citation counts for scholarly articles using **Best Count (All Sources)**, **Google Scholar**, **Crossref**, **OpenAlex**, **Semantic Scholar**, and **INSPIRE-HEP**.

---

## 📥 Download & Installation (Zotero 7 – 10)

| Package | Direct Download Link | Target Version |
| :--- | :--- | :--- |
| **`zoterocitationcountsmanager-2.4.2-zotero10.xpi`** | [**⬇️ Download Latest `.xpi` Installer (v2.4.2)**](https://github.com/karwanoa/ZoteroCitationCountsManager/releases/download/v2.4.2/zoterocitationcountsmanager-2.4.2-zotero10.xpi) *(or [direct repo mirror](https://raw.githubusercontent.com/karwanoa/ZoteroCitationCountsManager/main/zoterocitationcountsmanager-2.4.2-zotero10.xpi))* | **Zotero 7.0 – 10.*** |

> **Note for Firefox users**: Right-click the download button above and select **"Save Link As..."** so Firefox saves the `.xpi` file to your computer instead of trying to install it as a browser add-on.

### How to Install in Zotero
1. Download [**`zoterocitationcountsmanager-2.4.2-zotero10.xpi`**](https://github.com/karwanoa/ZoteroCitationCountsManager/releases/download/v2.4.2/zoterocitationcountsmanager-2.4.2-zotero10.xpi).
2. Open Zotero and go to **Tools → Plugins** (or **Tools → Add-ons**).
3. Click the gear icon (**⚙️**) in the top-right corner and select **Install Plugin From File...**
4. Choose the downloaded `zoterocitationcountsmanager-2.4.2-zotero10.xpi` file.

---

## ✨ What's New in v2.4.2 (Zotero 10 Release)

- **Strict Title Matching & Google Scholar Author Profile Verification (`_isStrictTitleMatch`)**: Eliminates false-positive `10` or `28` citation inflation on multi-word domain titles (such as Kurdish Sorani NLP studies) by requiring all distinctive domain tokens and `>= 90%` token overlap, plus direct Google Scholar Author Profile verification (`gsc_a_tr`).
- **Clean `Extra` Field Overwrite Across Restarts**: Replaces all prior citation count lines (`28 citations (...)`, `10 citations (...)`, `Citations: ...`) on update so stale counts never persist or accumulate across Zotero restarts.
- **Single-Pass `Best Count (All Sources)` & `Google Scholar`**: Queries Crossref, OpenAlex, Semantic Scholar, and Google Scholar in a single pass without redundant fallback loops.
- **Zotero 8, 9 & 10 Compatibility**: Updated manifest boundaries (`strict_max_version: "10.*"`), Firefox 140 ESR `loadSubScriptWithOptions({ allowUnsafeURL: true })` support for `jar:file:` XPIs, and isolated `Cu.Sandbox` preference pane compatibility.
- **Persisted Custom Column & PDF Annotation Guard**: Column width, visibility, and sort direction persist across Zotero restarts via `zoteroPersist`, and PDF annotations/notes are safely skipped.

## Acknowledgements

Maintained at [karwanoa/ZoteroCitationCountsManager](https://github.com/karwanoa/ZoteroCitationCountsManager). This plugin is an enhanced Zotero 10 adaptation of FrLars21's [ZoteroCitationCountsManager](https://github.com/FrLars21/ZoteroCitationCountsManager), which refactored Erik Schnetter's [Zotero Citation Counts Manager](https://github.com/eschnett/zotero-citationcounts), based on [Zotero DOI Manager](https://github.com/bwiernik/zotero-shortdoi) by Brenton Wiernik and [Zotero Google Scholar Citations](https://github.com/beloglazov/zotero-scholar-citations) by Anton Beloglazov.

## License

Distributed under the **Mozilla Public License (MPL) Version 2.0**. See [`LICENSE`](LICENSE) for the full license text.
