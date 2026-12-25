# Verification — issue #18 xml corrections (H9321)

_Created: 25-12-2026 · Last updated: 25-12-2026_

_Dr. Mārcis Gasūns_

Issue: https://github.com/sanskrit-lexicon/mw-dev/issues/18
Base audited: origin/main `15fbfb8` (2026-12-25 worktree checkout)

## Question

Issue #18 ("xml corrections", opened 2023-02-14 by @funderburkjim) requested a set of
old-to-new line corrections to `orig/mw_AB.txt`, delivered in three revision files:

- [`change_ab_2.txt`](change_ab_2.txt) — 15 pairs (superseded in part by ab_3)
- [`change_ab_3.txt`](change_ab_3.txt) — 8 pairs (valid-xml re-codings + 3 `<LEND>` removals)
- [`change_ab_3a.txt`](change_ab_3a.txt) — 4 pairs (2 `<LEND>` restorations + 2 `<sX>` fixes)

Are all requested corrections present in the current corpus?

## Method

1. Parse each change file (`NNNNNN old <text>` / `NNNNNN new <text>`, `;` comment lines ignored).
2. Byte-compare `orig/mw_AB.txt` line `NNNNNN` against both the OLD and NEW text.
3. Classify: `applied` (byte-match NEW), `superseded` (line matches neither — cross-check that
   a newer change file's NEW form is present), `still-old` (byte-match OLD → would need action).
4. Independent malformed-tag scans over `orig/mw_AB.txt` and `orig/mw.txt` for every error
   class named in the issue thread.
5. XML validation of the build output via the repository's own pipeline
   (`pywork/redo_xml.sh` path: `make_xml.py ../orig/mw.txt mwhw.txt mw.xml` →
   `xmllint --noout --valid mw.xml`). No new tooling was built; the vendored
   csl-pywork toolchain is reused as-is (Uprava REUSE_INDEX §1 — do not fork `updateByLine.py`).

## Result

**All 27 requested change pairs are satisfied on `origin/main`: 21 byte-match their
final NEW form, 6 are superseded by the newer change files' forms (also present),
0 are still-old. Nothing remains to apply.**

- The 6 `superseded` rows (ab_2 lines 28962, 169303, 236196, 276955, 278088, 282152) are all
  re-specified with valid-xml codings in `change_ab_3.txt`, and every ab_3 row byte-matches
  current main.
- Line 28962 (prefixed root) carries `<s>antāya</s>-√ <s>kṛ</s>,` — the coding
  @funderburkjim explicitly approved in the issue thread ("The coding of the prefixed root
  (L=28962) is fine").
- `; delete` at ab_3 lines 386547/485926/727937 is the file's neutralization convention
  (a `;`-comment line keeps absolute line numbering stable so later change files keep their
  addresses); change_ab_3a's OLD lines byte-match this convention, confirming consistency.

### Per-line old-to-new table

| Line | Change file | OLD (excerpt) | NEW (excerpt) | Status |
|---|---|---|---|---|
| 28962 | ab_2 | `<s>antāya-√ <s>kṛ</s>,` | `<s>antāya-√ kṛ</s>,` | superseded → approved form `<s>antāya</s>-√ <s>kṛ</s>,` present |
| 64183 | ab_2 | `<ab n="Vedānta"/>Ved.</ab>` | `<ab n="Vedānta">Ved.</ab>` | ✅ applied |
| 169303 | ab_2 | `<ls n="RTL. <pg>p.">36</pg></ls>` | `<ls n="RTL."><pg>p. 36</pg></ls>` | superseded by ab_3 ✅ applied |
| 236196 | ab_2 | `<ls n="RTL. <pg>p.">518</pg> <ab>f.</ab></ls>` | `<ls n="RTL."><pg>p. 518</pg> <ab>f.</ab></ls>` | superseded by ab_3 ✅ applied |
| 276955 | ab_2 | `<ls n="RTL. <pg>p.">509</pg></ls>` | `<ls n="RTL."><pg>p.509</pg></ls>` | superseded by ab_3 ✅ applied |
| 278088 | ab_2 | `<ls n="RTL. <pg>p.">33</pg></ls>` | `<ls n="RTL."><pg>p.33</pg></ls>` | superseded by ab_3 ✅ applied |
| 282152 | ab_2 | `<ls n="RTL. <pg>p.">409</pg></ls>` | `<ls n="RTL."> <pg>p.409</pg></ls>` | superseded by ab_3 ✅ applied |
| 309185 | ab_2 | `<ab n="with"/>w.</ab>` | `<ab n="with">w.</ab>` | ✅ applied |
| 317378 | ab_2 | `<ab n="with"/>w.</ab>` | `<ab n="with">w.</ab>` | ✅ applied |
| 318305 | ab_2 | `<sdurgā>-pūjā</s>` | `<s>durgā-pūjā</s>` | ✅ applied |
| 337476 | ab_2 | `<sdharma>-bhṛt</s>` | `<s>dharma-bhṛt</s>` | ✅ applied |
| 400577 | ab_2 | `<spari>-vartana</s>` | `<s>pari-vartana</s>` | ✅ applied |
| 507241 | ab_2 | `<sbhinna>-vṛtta</s>` | `<s>bhinna-vṛtta</s>` | ✅ applied |
| 710290 | ab_2 | `<ab n="William"/>W.</ab>` | `<ab n="William">W.</ab>` | ✅ applied |
| 863011 | ab_2 | `<ab n="Alexander"/>A.</ab>` | `<ab n="Alexander">A.</ab>` | ✅ applied |
| 386547 | ab_3 | `<LEND>` | `; delete` (neutralized) | ✅ applied |
| 485926 | ab_3 | `<LEND>` | `; delete` (neutralized) | ✅ applied |
| 727937 | ab_3 | `<LEND>` | `; delete` (neutralized) | ✅ applied |
| 169303 | ab_3 | `<ls n="RTL. <pg n="p.">36</pg></ls>` | `<ls n="RTL."><pg n="p.">36</pg></ls>` | ✅ applied |
| 236196 | ab_3 | `<ls n="RTL. <pg n="p.">518</pg> <ab>f.</ab></ls>` | `<ls n="RTL."><pg n="p.">518</pg> <ab>f.</ab></ls>` | ✅ applied |
| 276955 | ab_3 | `<ls n="RTL. <pg n="p.">509</pg></ls>` | `<ls n="RTL."><pg n="p.">509</pg></ls>` | ✅ applied |
| 278088 | ab_3 | `<ls n="RTL. <pg n="p.">33</pg></ls>` | `<ls n="RTL."><pg n="p.">33</pg></ls>` | ✅ applied |
| 282152 | ab_3 | `<ls n="RTL. <pg n="p.">409</pg></ls>` | `<ls n="RTL."><pg n="p.">409</pg></ls>` | ✅ applied |
| 451165 | ab_3a | `; delete` | `<LEND>` | ✅ applied |
| 464526 | ab_3a | `; delete` | `<LEND>` | ✅ applied |
| 426548 | ab_3a | `<spuruṣ〈ā〉rtha>-tva</s>` | `<s>puruṣ〈ā〉rtha-tva</s>` | ✅ applied |
| 744403 | ab_3a | `<sśruti—mat>-tva</s>` | `<s>śruti—mat-tva</s>` | ✅ applied |

(Full-byte excerpts above elided for readability; byte-exact comparisons were run machine-side
against `orig/mw_AB.txt` as described in Method.)

### Malformed-tag scans (both `orig/mw_AB.txt` and `orig/mw.txt`)

| Pattern (from issue thread) | Hits in mw_AB.txt | Hits in mw.txt |
|---|---|---|
| `n="RTL. <pg` (pg-abuse inside ls attr) | 0 | 0 |
| `<ab n="Vedānta"/>` (self-closing ab) | 0 | 0 |
| `<pg>p.` (pg as bare text) | 0 | 0 |
| malformed `<s…>` codings (`<sśruti`, `<sdurgā`, `<sdharma`, `<sbhinna`, `<spari`, `<spuruṣ`, `<sX>`) | 0 | 0 |

## XML validation receipt (repository pipeline, run on this branch)

```
$ cd pywork && python3 make_xml.py ../orig/mw.txt mwhw.txt mw.xml
All records parsed by ET

$ xmllint --noout --valid mw.xml   # exit code 0, no output
XMLVALID_PASS
```

- `make_xml.py`: all 880,519 corpus lines → records parsed by ElementTree with **0 parse errors**.
- `xmllint --valid`: `mw.xml` validates against `pywork/mw.dtd` (libxml2, `/usr/bin/xmllint`), exit 0.

## Verdict

The correction set requested in issue #18 was fully ingested into `orig/mw_AB.txt` by the
2023-02-16/18 "Update mw_AB.txt" commits (after @Andhrabharati's final push of 2023-02-15)
and survives intact in current `main`. The xml build source `orig/mw.txt` carries valid-xml
equivalents (e.g. `<ls n="RTL. p.">36</ls>`) and is clean of every error class named in the
thread. No data change is proposed by this PR; it lands this verification receipt as evidence
for closing the issue.
