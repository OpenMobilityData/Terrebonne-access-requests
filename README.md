# Terrebonne access requests

Records released under Quebec's *Act respecting Access to documents held by public bodies and the Protection of personal information* (CQLR, c. A-2.1) concerning the protected bike lane on rue de Terrebonne in the borough of Côte-des-Neiges–Notre-Dame-de-Grâce, Montréal.

The lane was built in 2024 along about 2.5 km of Terrebonne (St-Ignatius to Girouard). In its first year, July 26, 2025 to July 25, 2026, the borough's loop counter at Kensington recorded 135,276 bicycle passages and 501,817 motor vehicles on the street (summed from the daily totals the borough released under 2026-581, bundle 01, [pp. 74–81](https://openmobilitydata.github.io/Terrebonne-access-requests/2026-581/raw/01_emails_mandate_counts.pdf#page=74), as parsed in [`2026-581/derived/`](2026-581/derived/)). In October 2026 the borough announced that one direction would be converted to parking each winter. The requests collected here were filed by a resident to obtain the data and documents behind that proposal, and the releases are published here exactly as received so that anyone can check what the borough's own files, and the City's, say. Material we derive from them — executive summaries (in English and French), parsed tables, scripts — is kept apart under each request's `derived/` folder so that the record and the reading of it are never confused.

## How the repository is organized

```
<file no.>/            one folder per access request
    README.md          context, page map, what was withheld and on what grounds
    raw/               documents exactly as received; never edited
        act_extracts/  statutory extracts and notice of recourse supplied with the response
    derived/           anything made from the raw release: summaries (_en/_fr), parsed data, scripts
        ocr/           the full text of every raw PDF, page by page (text layer, or OCR for image-only pages)
```

Rules:

- Nothing in `raw/` is ever modified; a correction to a derived file is a new version with a note.
- Every derived file names its source: the release number, bundle and pages. A CSV carries no comment lines, so that it parses in any tool; its source is given in the folder README's table.
- The PDF of a derived document is committed next to its source so the version cited is the version in the repository.
- **Full text for search** (`derived/ocr/`, November 8, 2026): one `.txt` per raw PDF, same relative path plus `.txt`, one block per page headed « page N (text layer) » or « page N (OCR) ». Many released pages are images (scans, and pages flattened by redaction), which a PDF search does not see: 2026-581's bundle 01 has 35 such pages, among them the e-mail of August 13, 2026 on page 1. Those pages are read by Tesseract (French and English models, 300 dpi); the OCR text is a machine reading, unchecked, for finding pages only: quote from the page image. Redacted areas yield no text. Built by `tools/ocr_text.py <file no.>`.

## Requests

| File no. | Filed | Answered | Subject | Folder |
|---|---|---|---|---|
| 2025-081 | 2025-02-24 | 2025-03-06 | The petitions against the lane as tabled with the borough on February 2, 2024 (87-page scan, personal information blacked out); derived counts by source and borough | [`2025-081/`](2025-081/) |
| 2025-12847 | 2025-11-26/27 (borough file 2025-695, transferred to the City 2025-11-27 under s. 46) | 2026-01-06 | *City of Montréal.* The "audit" by the SUM referred to by the borough mayor at the council meeting of November 26, 2025: an internal note of November 10, 2025 ("Réseau cyclable – Audits correctifs et préventifs") and six annexes | [`2025-12847/`](2025-12847/) |
| 2025-697 | 2025-11-27 | 2025-12-19 | All traffic count data held by the borough for rue de Terrebonne from June 1, 2024, and the make, model and location of the counting equipment (loop counter at Kensington; Eco-Counter ZELT EVO) | [`2025-697/`](2025-697/) |
| 2026-300 | 2026-05-06 | 2026-06-04 | Hourly bicycle (by direction) and motor-vehicle counts from the Kensington loop counter, July 26, 2025 – May 11, 2026; derived analysis of winter use against snow-loading days | [`2026-300/`](2026-300/) |
| 2026-581 | 2026-09-11 | 2026-10-09 (reconsideration refused 2026-11-06) | Origin, procurement, scope, data and deliverables of the 2026 engineering study on Terrebonne (Les Services EXP inc.) | [`2026-581/`](2026-581/) |
| 2026-634 | 2026-10-08 | 2026-11-06 | Final report of the 2026 study (refused, ss. 37, 39, 9) and the material referred to at the council meeting of 2026-10-06: the engineering division's briefing of Dec 3, 2025 (« conçu pour un usage quatre saisons »), its Eco-Compteur presentation, the « MAJ 2025 » count deck, EXP's 2022 guiding-principles note, and the service request of Oct 6, 2026 for the winter plans (parking-supply analysis, functional and safety validation, plans due Nov 27) | [`2026-634/`](2026-634/) |
| 2026-689 | 2026-10-29 | 2026-11-26 | Correspondence between the borough and the English Montreal School Board on rue de Terrebonne (June 2024 to February 2025): the EMSB's letter of November 22, 2024 as received, the exchanges with the principals of the Mackay Centre / Philip E. Layton and Willingdon schools (parents' drop-off, crossing guard, winter maintenance), the notice of the letter to council members; no reply to the letter, nothing before June 2024 or after February 2025 | [`2026-689/`](2026-689/) |
| 2026-749 | 2026-11-18 | 2026-12-17 | Decision file 1266880005 (the offer of November 2, 2026): two e-mails of the City's mobility service (SUM) to the borough under the SUM's file SUM_CDN26-0824, of September 8 and November 6, 2026, bodies blacked out (ss. 37, 39); the consultant's study refused again; no document traced on the legal basis, the fire department's approval or an engineer's signature, left to the City's Service du greffe | [`2026-749/`](2026-749/) |

## Provenance and use

**The requester's personal information.** In every request, response or e-mail thread published here, the requester's name stays; his e-mail address, home address and telephone number are blacked out before publication (`tools/redact_owner_info.py`; the treated pages become images, the other pages are untouched). Public bodies' addresses and staff e-mails stay as released.

The documents are reproduced exactly as released by the borough, including its redactions. Names and work addresses of public officials and of the consultant's staff appear as the borough left them. The releases are public records. The releases themselves (`raw/`) keep their status as public records and are not licensed here. The READMEs and the contents of the `derived/` folders are published under CC BY 4.0 ([`LICENSE`](LICENSE)); code under the MIT licence ([`LICENSE-CODE`](LICENSE-CODE)).

Quotations from these documents in other work should cite the file number and the PDF page of the released bundle, e.g. "2026-581, bundle 01, p. 8".

### Edit history

Everything in this repository was written in the open. The complete edit history of every file, including the derived documents, is public through the [commit log](https://github.com/OpenMobilityData/Terrebonne-access-requests/commits/main) and the diffs: each change to a summary can be traced to the commit that made it, with the reason given in the commit message, and earlier versions can be retrieved by their version tag (the `YYYY-MM-DD-hh-mm-ss` stamp in each document's footer and PDF metadata). Corrections made along the way, such as the re-sourcing of the "99%" figure on October 10, are in that record rather than silently overwritten.

## Use of AI

Much of the code and many of the drafts in this repository were produced with an AI assistant, Anthropic's Claude, in interactive sessions directed by the author. The author chose the questions, supplied the sources, reviewed every output, and checked every quotation, page reference and figure against the documents; the author alone is responsible for the content. Commits to which the assistant contributed name it as co-author, so the division of work is visible in the history, and errors found in its work are corrected in the open like any other. Nothing in `raw/` is edited by anyone, human or machine. The practice follows the principles of the European Commission's « Living guidelines on the responsible use of generative AI in research » (Directorate-General for Research and Innovation with the European Research Area Forum, first published March 20, 2024 and updated since; [document page](https://research-and-innovation.ec.europa.eu/document/2b6cf7e5-36ac-41cb-aab5-0d32050143dc_en)): the researcher remains responsible for the output, the use of the tool is disclosed, sources and facts are verified, privacy and third-party rights are respected, and the tool is never an author.

Everything is open to review: all source code, documents and data in this repository are publicly visible, as is the complete change log of every file. Anyone is welcome to read any of it and check it for errors and omissions. Anyone with a concern is welcome to open an issue on GitHub; every issue submitted is publicly visible, as is its answer.

## Related

- [`Terrebonne-open-sources`](https://github.com/OpenMobilityData/Terrebonne-open-sources) — public documents on the lane obtained from open sources rather than under the Act: the 2023 EXP mobility study, the 2020–2021 working committee's documents, the 2024 council approvals, and others, with their provenance; also the transcript and fact check of the councillor's CBC *Daybreak* interview of October 9, 2026.
- [`BikeStat`](https://github.com/OpenMobilityData/BikeStat) — web app for the counter data.

## About the author

The requests were filed, and the derived documents written, by Rick Hoge, a researcher in the Faculty of Medicine at McGill University. The views expressed here are the author's own and do not reflect the position of any institution or organization. Unless otherwise indicated, analyses presented here should be considered preliminary pre-peer-review drafts - feedback from other researchers and members of the public is welcome in the GitHub 'Issues' board.

Nothing in this repository should be considered an engineering opinion or legal advice.
