+++
title = "Source acquisition"
description = "Where to obtain public-domain and openly-licensed source texts for Wheel of Heaven Translations, by tradition and language, how the licence of a print-based source is reasoned, and the file format the project standardises on."
weight = 50
+++

A Wheel of Heaven Translation is only as good as its source.
This page lists the canonical openly-licensed source editions per
tradition, the access pattern for each, and the file format the
project stores them in.

The non-negotiable: the source must be either Public Domain, CC0,
or a project-cleared licence. A WoH Translation cannot rest on a
copyrighted critical edition; the project's audit trail requires
that any reader can re-fetch the source themselves and verify the
pointed/transliterated text the translation is built from.

## Licence reasoning for print-based sources

Since the 2026-11 library round, most new sources are read directly from scans of old printed editions.
The licence reasoning follows the same four steps for each one.
Each source file records the reasoning in `source.license`.

1. **PD in the source country.**
   Check the author's or editor's death date, or the publication date for a corporate or anonymous work, against that country's term.
   Record which rule applies (for example life+50 in Japan and Korea for deaths before the later extensions, 70 years p.m.a. in Germany).
2. **PD in the United States.**
   Check the publication year against the US 95-year rule.
   A work first published in 1929 entered the US public domain on 2025-01-01; a 1932 work enters it on 2028-01-01.
   URAA restoration can keep a foreign work under US copyright after it is PD at home; check it whenever the print is after 1929.
3. **The scan adds no copyright.**
   A faithful photographic reproduction of a public-domain page creates no new work (US: *Bridgeman v. Corel*; Japanese and Korean law also require originality).
   Library reuse terms attach to the images themselves.
   The project does not republish the images; it publishes its own transcription.
4. **E-texts are cross-checks only.**
   Non-commercial or share-alike e-texts (CBETA, Wikisource, the Bahá'í Reference Library documents, daotam.info) may be used to collate a reading.
   They are never the copy source.
   The transcription is made by hand from the page images, and a second reader checks it independently against the scan.
   The second read is recorded in `source.verificationStatus`.

## Hebrew Bible

### Canonical source

**Tanach with Ta'amei Hamikra (Westminster Leningrad Codex with
vowel points and cantillation marks).**

- **Edition.** The Westminster Leningrad Codex is the standard
  modern critical edition of the Hebrew Bible. The
  "Tanach with Ta'amei Hamikra" variant adds the cantillation
  marks (the *te'amim*), which the project preserves in source
  files because they affect translation choices (athnach, pasuq,
  zaqef, etc. mark major syntactic divisions that English
  punctuation should reflect).
- **License.** Public Domain.
- **Authoritative URL.** <http://www.tanach.us/Tanach.xml>
- **Practical access.** The Sefaria public API at
  `sefaria.org/api/v3/texts/{Book}.{Chapter}` returns clean JSON
  with the pointed Hebrew and verse divisions. The Sefaria text
  edition `"Tanach with Ta'amei Hamikra"` should be specified to
  get the cantillated form.
- **Refid convention.** `{BOOK-CODE}-{chapter}:{verse}`, e.g.
  `GEN-1:1`. Book codes follow the SBL Handbook abbreviations
  (`GEN`, `EXO`, `LEV`, `NUM`, `DEU`, `JOS`, `JDG`, `RUT`, `1SA`,
  `2SA`, `1KI`, `2KI`, `1CH`, `2CH`, `EZR`, `NEH`, `EST`, `JOB`,
  `PSA`, `PRO`, `ECC`, `SNG`, `ISA`, `JER`, `LAM`, `EZK`, `DAN`,
  `HOS`, `JOL`, `AMO`, `OBA`, `JON`, `MIC`, `NAM`, `HAB`, `ZEP`,
  `HAG`, `ZEC`, `MAL`).

### Reference PD translations

For the Translator's fallback (where the glossary is silent):

- **American Standard Version (ASV) 1901.** The current
  WoH-project reference for Hebrew Bible Translator-default.
  Public Domain. Available via Sefaria, BibleGateway, and many
  others. Closest 20th-century formal-equivalence translation
  free of copyright.
- **Optional second reference:** the JPS 1917 Tanakh (Public
  Domain) for Jewish-tradition readings, especially the
  primaeval-history section where it diverges from Christian
  translations.

### Lexical reference (Editor and Reviewer use)

- **BDB** — Brown-Driver-Briggs, *A Hebrew and English Lexicon of
  the Old Testament*. Public Domain.
- **HALOT** — Koehler-Baumgartner, *The Hebrew and Aramaic
  Lexicon of the Old Testament*. Copyrighted; project access via
  scholarly references only.
- **NIDOTTE** — VanGemeren (ed.), *New International Dictionary
  of Old Testament Theology and Exegesis*. Copyrighted.
- **TDOT** — Botterweck-Ringgren, *Theological Dictionary of the
  Old Testament*. Copyrighted.

## Greek New Testament

### Canonical source

**Tregelles Greek New Testament (1857–1879).**

- **Edition.** Samuel Prideaux Tregelles' critical edition; the
  oldest Public Domain critical edition of the Greek NT. Available
  in transcription via the Tyndale House STEP project.
- **License.** Public Domain.
- **Authoritative URL.** Tyndale House STEP Bible project
  (<https://stepbible.org/>).
- **Practical access.** STEP Bible API; also OpenText resources.

### Alternative source

**SBLGNT — SBL Greek New Testament (2010).**

- **Edition.** Society of Biblical Literature edition, Michael W.
  Holmes (ed.).
- **License.** Free for non-commercial scholarly use; commercial
  redistribution requires SBL permission. The WoH project is CC0
  and would need SBL clearance for direct redistribution of the
  text body.
- **Status.** Use as scholarly reference but not as the source
  text the project ships.

### Reference PD translations

- **King James Version (KJV) 1611/1769.** Public Domain.
- **American Standard Version (ASV) 1901.** Public Domain.
- **Tregelles' own English New Testament**, where it exists. Public
  Domain.

### Lexical reference

- **BDAG** — Bauer-Danker-Arndt-Gingrich, *A Greek-English Lexicon
  of the New Testament*. Copyrighted.
- **LSJ** — Liddell-Scott-Jones, *A Greek-English Lexicon*. Public
  Domain (older editions). The 9th edition supplements are
  copyrighted.
- **Louw-Nida** — *Greek-English Lexicon Based on Semantic
  Domains*. Copyrighted.
- **Thayer's** — Joseph Thayer, *Greek-English Lexicon of the New
  Testament*. Public Domain. Older and weaker than BDAG but
  citable.

### Refid convention

`{BOOK-CODE}-{chapter}:{verse}`, e.g. `MAT-13:3`, `JOH-1:1`,
`REV-4:1`. SBL Handbook book codes (`MAT`, `MRK`, `LUK`, `JOH`,
`ACT`, `ROM`, `1CO`, `2CO`, `GAL`, `EPH`, `PHP`, `COL`, `1TH`,
`2TH`, `1TI`, `2TI`, `TIT`, `PHM`, `HEB`, `JAS`, `1PE`, `2PE`,
`1JN`, `2JN`, `3JN`, `JUD`, `REV`).

## Akkadian (Mesopotamian)

### Canonical sources

**CDLI (Cuneiform Digital Library Initiative).**

- **Resource.** Comprehensive transliterations of cuneiform texts
  with metadata. Lookups via CDLI numbers (P-numbers).
- **License.** CC-BY-NC-SA for the texts; attribution required.
  Project status: can be used as reference; for shipping in the
  Library a project-cleared agreement may be needed for some
  specific texts.
- **URL.** <https://cdli.mpiwg-berlin.mpg.de/>

**ETCSL (Electronic Text Corpus of Sumerian Literature) — also
includes some Akkadian.**

- **Resource.** Oxford's comprehensive Sumerian text corpus with
  English translations.
- **License.** Copyright of the ETCSL authors; the archived corpus is
  CC BY-NC-SA. Collation and reference only: neither the composite
  text nor the English translation may be copied into a CC0 book, and
  the Translator does not use the English.
- **URL.** <https://etcsl.orinst.ox.ac.uk/>

**Open Richly Annotated Cuneiform Corpus (ORACC).**

- **Resource.** Critical-edition-style transliterations of
  Akkadian and Sumerian texts with lemma-level annotation.
- **License.** Project-by-project; most are open access. Verify
  per text.
- **URL.** <http://oracc.museum.upenn.edu/>

### Reference scholarly editions

- **Andrew George, *The Babylonian Gilgamesh Epic* (2003).** The
  standard critical edition of Gilgamesh. Copyrighted (Oxford
  University Press). Use as scholarly reference; do not ship.
- **Benjamin Foster, *Before the Muses* (3rd ed., 2005).** The
  standard English anthology of Akkadian literature.
  Copyrighted. Reference only.
- **Stephanie Dalley, *Myths from Mesopotamia* (1989, rev.
  2008).** Standard mid-academic English translation of Akkadian
  myths including Atrahasis, Enuma Elish, Gilgamesh. Copyrighted.

### Lexical reference

- **CAD** — *Chicago Assyrian Dictionary*. Open access:
  <https://isac.uchicago.edu/research/publications/chicago-assyrian-dictionary>.
  Comprehensive lexicon; PDF volumes downloadable.
- **AHw** — *Akkadisches Handwörterbuch* (von Soden). Copyrighted
  print only.

### Refid convention

For Gilgamesh: `GILG-{tablet-roman}:{line}`, e.g.
`GILG-XI:14` for Tablet XI line 14. Tablets are Roman numerals
(I–XII); the late Tablet XII is the appendix.

For other texts, use the project's source code (e.g. `ATRA` for
Atrahasis, `ENUM` for Enuma Elish) + standardised line numbering
per the critical edition.

## Sumerian

### Canonical source

**The oldest usable tablet publication in the public domain**: the
hand copies and photographs of the first editions, read twice blind
where practical.

### Reference corpus, not a copy text

**ETCSL (Electronic Text Corpus of Sumerian Literature).**

- **Resource.** Oxford-based corpus with line-by-line
  transliterations and English translations.
- **License.** Copyright of the ETCSL authors; the archived corpus is
  CC BY-NC-SA. Use it to find tablets and check line numbers, not as
  the text we translate or as a model for the English.
- **URL.** <https://etcsl.orinst.ox.ac.uk/>
- **Refid convention.** `{ETCSL-id}-{line}`, e.g.
  `ETCSL-1.7.4-15` for line 15 of *The Eridu Genesis* (ETCSL
  1.7.4). Or use the project's own slug code (`ERID` for
  Eridu Genesis, `ATRA` for Atrahasis Sumerian fragments).

### Lexical reference

- **ePSD2** — *Electronic Pennsylvania Sumerian Dictionary*. Open
  access at <http://oracc.museum.upenn.edu/epsd2/>.

## Egyptian (Pyramid Texts, Memphite Theology, etc.)

### Canonical source

**Open critical editions where available; specific PD older
editions for canonical Pyramid Text and Coffin Text material.**

- **Sethe, *Die altägyptischen Pyramidentexte* (1908–1922).**
  Public Domain.
- **Faulkner, *The Ancient Egyptian Pyramid Texts* (1969).**
  English translation; copyrighted.
- **Allen, *The Ancient Egyptian Pyramid Texts* (2005).** Modern
  English translation; copyrighted.

### Lexical reference

- **Faulkner, *A Concise Dictionary of Middle Egyptian* (1962).**
  Standard for working purposes; copyrighted.
- **Gardiner, *Egyptian Grammar* (3rd ed., 1957).** Standard
  grammar; copyrighted.

### Refid convention

`{TEXT-CODE}-{spell-id}:{line}`, e.g. `PT-228:1` for Pyramid Text
Utterance 228 line 1.

### Memphite Theology (Shabaka Stone)

- **Witness.** The Shabaka Stone, British Museum EA 498, is the only
  witness. Copy text: its first usable copy, J. H. Breasted, ZÄS 39
  (1901), Tafel I–II, Public Domain (archive.org
  `zeitschriftfr39brug`). British Museum photographs serve as reading
  copies only and are never republished.
- **Method.** Two blind readers per range record Gardiner codes on
  the plate; a referee settles every disagreement on enlarged crops.
  A. Erman, "Ein Denkmal memphitischer Theologie", SPAW 1911,
  916–950 (PD), whose typeset hieroglyphs are set from Breasted's
  copy, is a sign-identification and word-division aid: the plate
  wins, Erman's restorations are not taken, and his readings from
  the Berlin squeeze go into the notes only. Split columns are read
  right file first.
- **Reference PD translations.** Breasted 1901 (English) and Erman
  1911 (German).
- **Open checks.** K. Sethe, *Dramatische Texte* (UGAÄ 10, 1928; PD,
  no scan found); Sharpe (1837) and Bryant & Read (PSBA 23, 1901), not
  found; the Thesaurus Linguae Aegyptiae, not accessible to the
  project; an Egyptologist's review. Junker (1940), Lichtheim and
  Allen copyrighted.
- **Refid convention.** `MEMP-{column}{segment}` on Breasted's
  numbering, e.g. `MEMP-57`, `MEMP-13a`. Published as
  `memphite-theology-woh` (2026-12-15, Provisional).

## Qur'an (Arabic)

### Canonical source

**Tanzil.net.**

- **Resource.** Free, open Arabic Qur'an in multiple recensions
  (the standard Hafs from `Asim, Warsh from Nafi`, etc.). The
  default is the Uthmanic/Hafs text.
- **License.** Open for scholarly use; attribution required.
- **URL.** <https://tanzil.net/>
- **Refid convention.** `QUR-{sura}:{ayah}`, e.g. `QUR-21:1`,
  `QUR-54:1`, `QUR-56:15`.

### Reference PD translations

- **George Sale, *The Koran* (1734).** Oldest English translation
  of academic seriousness. Public Domain.
- **John Medows Rodwell, *The Koran* (1861).** Public Domain.
- **E. H. Palmer, *The Qur'an* (1880).** Public Domain.
- **Marmaduke Pickthall, *The Meaning of the Glorious Koran*
  (1930).** Public Domain in most jurisdictions.
  `quran-woh` shows it as the inline reference layer, transcribed
  from the 1930 Knopf printing (archive.org `MN40248ucmf_9`) and
  collated against a later e-text; the collation log is in the
  book's `work/` folder.
- **Abdullah Yusuf Ali, *The Holy Qur'an* (1934).** Public
  Domain.

### Lexical reference

- **Lane, *An Arabic-English Lexicon* (1863–1893).** Public
  Domain. Comprehensive classical Arabic lexicon; available at
  <http://www.tyndalearchive.com/tabs/lane/>.
- **Hava, *Arabic-English Dictionary* (1899).** Public Domain.
- **Wehr-Cowan, *A Dictionary of Modern Written Arabic*.** Modern
  reference; copyrighted.

### Special notes

The Qur'an translation work requires extra care for tradition-
respect:

- The project's Translation track is technically possible (working
  from Arabic with a transliteration map) but the Edition track
  (working from a PD English translation, applying the WoH
  glossary) is more commonly the right approach because the
  Arabic text is liturgical and the project does not benefit from
  a fresh Arabic-to-English rendering.
- Carve-outs for divine names (Allah, ar-Rahman, ar-Rahim) and
  the Throne (al-`Arsh) should be made explicit and conservative.
- The project should consult Muslim scholarship before shipping
  any speculative readings of Qur'anic verses.

## Pseudepigrapha (Book of Enoch, Jubilees, etc.)

### Canonical sources

**1 Enoch (Ethiopic):**

- **Charles, *The Book of Enoch* (1912).** Public Domain. The
  standard English translation through the 20th century;
  superseded scholarly by Nickelsburg/VanderKam but still cited.
- **Knibb, *The Ethiopic Book of Enoch* (1978).** Copyrighted.
  Scholarly reference only.
- **Nickelsburg, *1 Enoch 1: A Commentary on the Book of 1 Enoch,
  Chapters 1–36; 81–108* (2001).** Hermeneia. Copyrighted.
  Scholarly reference only.
- **Copy text of `book-of-enoch-woh` (2026-12):** two manuscripts, transcribed from their images.
  Chapters 1–32 follow the Greek Codex Panopolitanus (Cairo, CG 10759), from the plates in Lods 1893 (Public Domain).
  Chapters 33–36 and 72–82 follow the Ge'ez manuscript Gunda Gunde 151 (15th century), which also fills the gaps of the codex.
  Compared with British Library Or. 485 and with Charles's Ethiopic text of 1906 (Public Domain).
  Only our transcription is published, never the images.

**Jubilees:**

- **Charles, *The Book of Jubilees* (1902).** Public Domain.
- **VanderKam, *The Book of Jubilees* (1989).** Copyrighted.
- **Copy text of `jubilees-woh` (2026-12):** a Ge'ez manuscript of the 15th century, British Library, Endangered Archives Programme, EAP286/1/1/409, transcribed from its images.
  Gaps are filled from EAP286/1/1/414 (1505–1506), then from Charles's Ethiopic text of 1895 (Public Domain).
  Only our transcription is published, never the images.

### Refid convention

`ENO-{chapter}:{verse}` for 1 Enoch. `JUB-{chapter}:{verse}` for
Jubilees.

## Ugaritic (Levantine)

### Canonical source

**Copenhagen Ugaritic Corpus (CUC) — Text-Fabric dataset.**

- **Resource.** Consonantal Latin transliteration of 278 tablets
  with line / column / side annotation, including the complete
  Baal Cycle (KTU 1.1–1.7), Aqhat, Kirta, Rephaim, and Shachar &
  Shalim.
- **Licence.** **CC BY-NC 4.0.** Working base for in-house
  translation only; do not republish the transliteration verbatim
  under CC0. A book whose `source-uga-N.json` was built from CUC
  declares a `licensing` block on `_meta.json` recording the
  upstream NC term.
- **URL.** <https://github.com/DT-UCPH/cuc> (Zenodo DOI:
  10.5281/zenodo.10695308).
- **Refid convention.** KTU-anchored: `{CODE}-{tablet}:{column}:{line}`,
  e.g. `BAAL-1.3.i:5` or the simplified `AQHT-17:1`. The
  `baal-cycle-woh` book is the established precedent.

### Reference scholarly editions

- **KTU³** (Dietrich-Loretz-Sanmartín 2013) — the standard
  edition; copyrighted, reference only.
- **Smith & Pitard, *The Ugaritic Baal Cycle*, vol. 2 (Brill
  2009)** — definitive for KTU 1.3–1.4. Copyrighted.
- **Pardee, *The Baʿlu Myth* in COS vol. 1 (Brill 2003)** —
  copyrighted.
- **Virolleaud, *Syria* 12+ (1931 onwards)** — editiones
  principes; **enter US PD on a rolling 95-year schedule, Syria 12
  in Jan 2027**. Worth waiting for the start of an Ugaritic PD
  shelf.
- **Gibson, *Canaanite Myths and Legends* (Edinburgh 1978)** —
  copyrighted but heavily relied upon.

### Lexical reference

- **del Olmo Lete & Sanmartín, *A Dictionary of the Ugaritic
  Language in the Alphabetic Tradition* (DULAT)** — Brill,
  copyrighted.
- **Sivan, *A Grammar of the Ugaritic Language*** — copyrighted.

## Hittite and Hurrian (Anatolian)

### Canonical source

**Hethitologie-Portal Mainz (HPM) / *Mythen der Hethiter*
editions.**

- **Resource.** E. Rieken et al. line-by-line edition (partitura
  with German translation) of the Hittite mythological corpus —
  Kumarbi cycle (CTH 344, 345, 348, 364), Illuyanka (321),
  Telipinu (324), Elkunirša and Ašertu (342). Open access via the
  HPM portal.
- **Licence.** No Creative Commons licence stated. Treat as **FREE
  with open-access posture** — citation expected, redistribution
  permission requested explicitly per the
  [acquisition-program licence policy](@/contributing/content/library-acquisition.md#source-licence-classes).
- **URL.** <https://hethport.net/txhet_myth/textindex.php> (the old
  hethport.uni-wuerzburg.de URLs redirect here).
- **Refid convention.** `{CODE}-WOH-{column}:{line}` by the
  tablet's physical column and line, with the CTH number recorded in
  `_meta.json.composition`, e.g. `EMRG-WOH-I:9` = KUB 33.120 i 9
  (CTH 344 Song of Emergence); primed lines take `p`
  (`EMRG-WOH-III:27p`).
- **Open licensed alternative: TLHdig.** The edition pages state no
  licence, but the edition's data is deposited in TLHdig Beta 0.4
  (G. Müller, D. Prechel, E. Rieken, D. Schwemer 2026; Zenodo
  doi:10.5281/zenodo.24373727) under **CC BY 4.0**: one AOxml file
  per manuscript in `CTH 344_XML_MYTH/`, `CTH 345_XML_MYTH/` etc., with physical column and
  line numbers, break and damage marks per sign, a Unicode cuneiform
  rendering (`cu=`) and per-word lemma fields (`mrp`, German glosses).

### Song of Emergence from TLHdig (`song-of-emergence-woh`)

- **Copy text.** Tablet A, KBo 52.10+ = KUB 33.120+ (Ḫattuša, New
  Hittite copy, the oldest and fullest witness), from TLHdig Beta 0.4,
  markup converted to house notation only (`work/scripts/parse_col.py`,
  `build_source.py` / `build_source2.py` in the book folder); sign
  values, breaks and restorations are the edition's and are labelled
  as such. Column I (46 lines, round 1, 2026-12-14), column II
  (87 lines, round 2, 2026-12-19) and columns III–IV with the colophon
  and tablet B (106 lines, round 3, 2026-12-19) are released,
  Provisional: 239 lines, all that survives.
- **Licence.** Transliteration and cuneiform columns CC BY 4.0 with
  credit (the dataset builder adds it per column); translation, notes
  and glossary CC0.
- **Paragraphs.** Segments follow the edition's § numbers (§ 1–8 in
  column I, § 9′–17′ in column II), read from the edition's page for
  tablet A; they coincide with the tablet's rulings as TLHdig records
  them. Segment labels say only what the English says.
- **Conventions (founder rulings 2026-12-14/19).** The edition's
  restorations are bracketed in the English; within one word the
  whole English word is bracketed, but where one written group holds
  several English words (the connective *nu*, enclitic pronouns and
  particles, the enclitic -*a*) only the restored element's English
  is. No quotation marks where a speech's ends are lost; {d}UTU "the
  Sun-god", {d}EN.KI "Enki"; the colophon's song name GÁxÈ.A and the
  logographic scribal names are printed as written. "[…]" marks lost
  text and "…" an unread word. {d}IM, {d}10 and {d}IŠKUR are all "the
  Storm-god"; {d}A.A is "Ea" (inferred from TLHdig's lemma fields in
  column IV). Words not yet understood stay in Hittite. No reference
  English.
- **Tablet B (KUB 36.1).** Its right column runs beside A iii 26′–38′
  with different wording in places, so it is given as its own lines
  (`EMRG-WOH-B:{n}p`); each A line names its B parallel, paired by
  shared words or else by TLHdig clause id (`clb id`, one series for
  A and B; `clb nr`, the edition line number, is on A only). Where B
  preserves signs TLHdig restores on A, the line is
  `primary-with-fills` and the English keeps the words in [ ]. B's
  left column (`EMRG-WOH-B:L{n}p`) cannot be placed (TLHdig).
- **Primed and joined lines.** Columns III–IV use TLHdig Beta 0.4's
  column numbering (`EMRG-WOH-III:62pp` = iii 62″); for lines on
  joined pieces TLHdig gives the piece's own number and the column's,
  and the column's is used. In TLHdig, `<space/>` inside a break is a
  width estimate, not blank surface; a `<gap>` without `t="line"`
  marks something on the line itself.
- **Reader format.** A segment's `preceding_lacuna` must be an object
  (`type`, `text`, `approx_lines_missing`, `i18n.en`), not a string:
  the library template reads `.text` and fails the whole build on a
  string.
- **Open checks.** A Hittitologist's review (no Hittite dictionary
  was reachable; meanings rest on TLHdig's glosses); the check of
  line structure against the Mainz Fotoarchiv photographs (read only,
  never republished).

### Song of Ullikummi from TLHdig (`song-of-ullikummi-woh`)

- **Copy text and other copies.** The song survives on several
  copies of each tablet (TLHdig `CTH 345_XML_MYTH/`). Per tablet,
  exemplar A is the copy text (all Hittite copies are New Hittite,
  so the fullest is taken). By founder ruling (2026-12-19) a
  duplicate's line is given as its own line **only where A is lost**:
  the stretches are found by TLHdig clause id (`clb id`, one series
  for every copy of a tablet), and where two copies cover a stretch
  the one with more preserved signs carries the text
  (`ULLI-WOH-1C.II:18` = copy C, column II, line 18). Where A and a
  copy both survive, the copy's line is in `duplicates[]`; a clause
  the edition marks "Kolon fehlt in A" is a variant of A, given in a
  note, not as a line; so is a longer passage A does not have although
  its text runs on (Tablet II: "Die Kola 45-54 sind in A nicht
  vorhanden", C iv 12–17). Tablet I (204 lines: A 153, B and C 51) was
  released Provisional on 2026-12-19, Tablet II (129 lines: A 121, B 8
  for the lost opening; `work/scripts/build_u2.py`) on 2026-12-20, and
  Tablet III (235 lines: A 205, F 11 and B 2 where A is lost, and the
  unplaced fragment CTH 345.I.3.2 with 17 lines; `work/scripts/build_u3.py`)
  the same day. The unplaced fragment has its own clause series and is
  given at the end of the chapter, unpaired; where it resembles lines
  of A, the note says so without placing it. TLHdig's per-line piece
  numbers (€n) do not always follow the piece list in the file header
  (for Tablet III the header's €2 is an 11-line fragment with other
  text): Tablet III's witnesses give the €n, not a publication number.
  The seven small unplaced fragments CTH 345.I.4–I.10 (65 lines, one
  manuscript each; `work/scripts/build_u4.py`) are chapter 4, released
  the same day (`ULLI-WOH-4.I4:1p` = fragment I.4, line 1′). Each is
  read alone: nothing is restored or identified from another fragment.
- **Restored person endings (founder rulings 2026-12-20).** When the
  edition restores the verb ending that carries the subject, the
  English pronoun goes inside the bracket ("[he carried]"); when the
  ending survives and only the stem is restored, outside ("he
  [drank]"). Bare "he"/"she" where a written ending carries the
  person; "(he)" only where English supplies a subject nothing written
  carries. A left-edge line TLHdig leaves unnumbered ("{€4} lk. Rd.")
  is numbered 1.
- **Further notation (founder rulings 2026-12-20, from Tablet III).**
  Where a clause begins in a break, no pronoun is supplied. A one-sign
  enclitic whose sign is partly restored is bracketed ("[and]",
  "[him]"); Tablets I–II were aligned. A (?) outside a bracket marks a
  doubtful restoration, inside it a doubtful meaning ("[divided(?)]").
- **Word-beginnings (founder ruling 2026-12-20, from the fragments).**
  Where the edition leaves a word open after its first sign or signs
  and the word is not certain, the English keeps the Hittite
  ("*ne[pi](?)*-…") and the note names the likely word. Tablet III was
  aligned; Tablets I–II print such beginnings as "…".
- **Fills, matched sign by sign.** A fill records signs the edition
  restores on A that another copy preserves. The builder
  (`work/scripts/build_u1.py`) compares the two words sign by sign
  (separators ignored, so B's two-word "GIŠ {d}INANNA" matches A's
  "GIŠ.{d}INANNA") and credits every copy that preserves the most;
  a spelling difference (A [KUR-ma] against C KUR-TI-ma) is not a
  fill but a note. Reviewers check each fill against the copy's line.
- **TLHdig file quirks.** `KUB 33.98.xml` (copy B unjoined) is
  malformed; its text is taken from the joined `KUB 33.98+.xml` and
  only its clause ids from the unjoined file. Labels may put the
  column first ("Vs. II 12/1′") or carry a letter ("Vs. I 10a");
  `ras_in`/`ras_fin` (written over an erasure, house `*x*`),
  `<surpl c>` (superfluous sign), `<c type="sign">` and
  `AO:ParagrNr c="Kolophon"` also occur. All are handled in
  `work/scripts/parse_any.py`.
- **Review files** go in `work/reviews/`, not beside the chapters:
  the dataset builder reads every `chapter-*.json` in the book folder.
- **Hurrian version** (CTH 345.II): recorded in `_meta.json`, not
  translated (founder ruling); KUB 45.64+ is in Middle Hittite
  script, the oldest Ullikummi witness.

### Illuyanka from TLHdig (`illuyanka-woh`)

- **Copy text.** CTH 321 (`CTH 321_XML_MYTH/`, eight copies, one
  clause series). All are New Hittite, so exemplar A (KBo 3.7), the
  only copy with four columns and a colophon, is the copy text.
  167 lines (A 123, B 15, C 14, D 15), two chapters, one telling in
  each; released Provisional on 2026-12-21. Builder:
  `work/scripts/build_i1.py`; `work/scripts/check_source.py` compares
  every line with the raw XML without using the parser.
- **Lines beside a damaged line (founder ruling 2026-12-21).** Where
  A's line has lost words that another copy preserves, that copy's
  line stands beside it as its own line, flagged and explained in the
  note (ten lines, e.g. C i 26′, D iii 4′). Repeated words stay.
- **Loss marks: a bracket edge apart from its word.** In TLHdig XML
  `<w>aš-š<del_in/>a</w> <w><del_fin/></w>` means that further text is
  lost; the edition's pages print "..." there. `parse_any.py` dropped
  this mark until 2026-12-21. Use the copy in
  `illuyanka-woh/work/scripts/`, and compare the loss marks with the
  edition's exemplar pages (hethport.net) before translating. The
  Song of Emergence and the Song of Ullikummi, built with the older
  script, were corrected on 2026-12-21. A word left open by its hyphen
  and a bracket still open at the line's end also mean lost text;
  "[ (_) ]" and "[ …? ]" are one mark each, not a loss beside it.
  Notes say "not preserved", not "not written", next to a loss.
- **The two tellings** are never used to fill or explain each other.
  *illuyanka-* is "the serpent" (founder ruling), the Hittite word in
  the note.
- **Cuneiform column.** TLHdig writes EZEN₄ with a private-use
  character and marks superfluous signs with "?°?"; the builder prints
  the sign's name instead.

### The Sun-god, the Cow and the Fisherman from TLHdig (`cow-and-fisherman-woh`)

- **Copy text.** CTH 363.1–.2: KUB 24.7, the only copy, and the
  fragment KBo 34.266, both New Hittite. 137 lines, two chapters;
  released Provisional on 2026-12-23. Builder:
  `work/scripts/build_c1.py`.
- **Two texts on one tablet.** TLHdig files KUB 24.7 under CTH 717, the
  hymn to Ishtar in its first half. The tale starts in col. ii after a
  gap of about nineteen lines; search by tablet number, not only by
  composition number.
- **A line with nothing left is still a line.** Col. iv 21″ holds only a
  break, with a ruling after it. A builder that drops lines without
  signs also drops the ruling and hides the loss; such a line must
  become a stated gap.
- **Slips in the deposit.** One line of col. iv is labelled Rs. III 31″
  (here iv 30″a), and in iii 64″ A-NA stands after the break instead of
  before the god's name. Both are kept as given and flagged.

### Appu and His Two Sons from TLHdig (`appu-woh`)

- **Copy text.** CTH 360.1–.4, every copy of the edition, and three
  fragments outside it (KBo 52.12, KBo 65.43, DBH 54.15). 203 lines,
  two chapters; released Provisional on 2026-12-23. Builder:
  `work/scripts/build_a1.py`.
- **When the running copy is the youngest.** Copy A (KUB 24.8 +
  KUB 36.60) is Late New Hittite; the dated others are New Hittite but
  mostly scraps. An older copy is the text where it has a connected
  stretch of text or is the only witness (B i 1″–8″, E, B ii 10′–12′,
  D with G, D with F); elsewhere A is the text, the older scraps are in
  `duplicates[]`, and a different reading in them is named in the note.
- **A colophon in the middle.** The colophon of A's first tablet
  (A iv 34) follows A iv 33 directly; the judgment scene after it is
  known only from the older copies D, G and H. Do not put a gap before
  a colophon unless the edition marks one.
- **Two copies, one scene.** Lines of D and G alternate there; a clause
  that runs over both is translated once.

### Elkunirsha and Ashertu from TLHdig (`elkunirsha-woh`)

- **Copy text.** CTH 342.1.1–342.2.5, twelve tablet files, in the
  edition's order. 201 lines, two chapters (the story; the ritual the
  edition calls a second version); released Provisional on 2026-12-23.
  Where copies overlap the older copy is the text: 1.1 B (KUB 36.34,
  New Hittite) before 1.1 A (KUB 36.35, Late New Hittite); 2.1 B
  before 2.1 A. Builder: `work/scripts/build_e1.py`.
- **A joined tablet.** Joins made after the edition put 342.2.2,
  342.2.3, 342.2.4 and the edition's 342.1.3 on one tablet (KBo 53.4 +
  KUB 36.38 + KUB 59.65 + CHDS 7.71). TLHdig labels its lines by
  fragment ("{€1+3} Vs. 3′/Vs. II 1′"); `join_labels.py` numbers them
  J 1–37 and keeps TLHdig's label and the edition copy of each
  fragment (`joinParts`). The separate files of those fragments are
  checks only.
- **A missing copy.** 342.1.2 B (KUB 36.37 (+) KUB 31.118) is not in the
  Beta 0.4 deposit; its place is a gap (as Hedammu 1 G and 8 A).
- **A gloss to ignore.** TLHdig's word aid offers the gods Sharrumma
  and Hashshushara for LUGAL and MUNUS.LUGAL; no god sign is written,
  so the English has "king" and "queen".

### Song of Silver from TLHdig (`song-of-silver-woh`)

- **Copy text.** CTH 364.1–.6, all six pieces of the edition from
  thirteen tablets, in the edition's order. 165 lines, two chapters;
  released Provisional on 2026-12-22. Where copies overlap, the older
  copy is the text: 2 A and 2 D (New Hittite script) before 2 B
  (KUB 36.18, Late New Hittite). Builder: `work/scripts/build_s1.py`.
- **A tablet outside the edition.** KBo 52.262, published later,
  repeats part of the opening; two of its lines are paired with HFAC 12
  by wording, the rest is named in the notes. Joins made after the
  edition (KUB 36.18 + KBo 26.113; KBo 22.80 + KBo 26.107) are recorded
  in the source file.
- **A gloss to ignore.** TLHdig's word aid often glosses KÙ.BABBAR as
  the city Ḫattuša (URU KÙ.BABBAR). Without the city determinative it is
  the hero's name: "Silver" for the person, "silver" for the metal
  (founder ruling, 2026-12-22).
- **A paragraph rule inside a word.** Bo 5019 writes one paragraph rule
  inside an empty word element; `parse_any.py` now reads it as the rule.

### Song of Hedammu from TLHdig (`song-of-hedammu-woh`)

- **Copy text.** CTH 348.I, sixteen pieces that carry the story, in the
  order the edition reconstructs. 410 lines, four chapters; released
  Provisional on 2026-12-21. Each line names its tablet. Builder:
  `work/scripts/build_h1.py`.
- **Two tablets are missing from the source.** Copies 1 G (KBo 26.71 and
  joined pieces) and 8 A (KUB 8.66 with KUB 33.86) are neither in the
  Beta 0.4 deposit nor in the online corpus. Their places are marked as
  gaps; the edition's own page has no reuse terms and was used only to
  check the transliteration.
- **The Sea.** The scribes write the word without the sign for a god.
  The English has "the Sea" for the person and "the sea" for the water,
  here and in the Song of Ullikummi (founder ruling, 2026-12-21).

### Telipinu from TLHdig (`telipinu-woh`)

- **Copy text.** CTH 324.1, the first version, in three copies.
  Exemplar A (KUB 17.10 + KBo 55.8, Middle Hittite script) is the copy
  text; eight lines come from B where A is lost. 184 lines, two
  chapters; released Provisional on 2026-12-21. The other versions
  (CTH 324.2 and following) are separate texts and never fill the
  first (founder ruling). KBo 55.8 keeps its own line count where it
  stands alone (`1.Ia`, `1.IIa`). Builder: `work/scripts/build_t1.py`.
- **Brackets that do not mean lost text.** Two cases look like a loss
  mark in the TLHdig XML and are not. An empty bracket inside one word
  element (`<w><del_in/><del_fin/></w>`) is a damaged edge; the
  edition's page prints "[]". It is written `[ ]`, and the English
  shows nothing. A word element holding only an opening bracket and a
  footnote (KUB 17.10 i 16′) belongs to the next word. The copy of
  `parse_any.py` in `telipinu-woh/work/scripts/` handles both; three
  published lines of the Song of Emergence and the Song of Ullikummi
  were corrected for the first case on 2026-12-21.
- **Repeated formulas** are worded alike each time: *karpi-* "wrath",
  *kardimiyatt-* "anger", *waštul* "offence", *šawar* "fury".
- **The other versions (chapters 3–6, 2026-12-22).** CTH 324.2, .3,
  .4, .7 and .8, 288 lines from twelve tablets; .5, .6 and .9 hold
  single words and are not translated. Per version the oldest copy is
  the text, by the script dates of the Konkordanz (Middle Hittite
  before New Hittite); a younger copy of the same version is the text
  only where the older is lost, and is otherwise a parallel paired by
  the edition's clause numbers. Words a parallel copy preserves stand
  in [ ] with the copy named in the note. Builder:
  `work/scripts/build_v1.py`; letter check: `check_versions.py`.
- **Two traps found there.** A column label that TLHdig uses twice in
  one file (KUB 33.6+, Rs. III) made the column parser overwrite the
  first piece: give each piece its own output name. TLHdig enters one
  word twice in KUB 33.11 ii 13′ and has a plain h in ii 25′; both are
  corrected in the builder and flagged on the line.
- **A published line corrected by a parallel.** KUB 33.8 iii 18′–19′
  has "your bed" in the sentence where KUB 17.10 ii 30′ was read
  "foremost(?)"; chapter 1 now follows HW²'s correction (founder ruling
  2026-12-22). Corrections of this kind go to the founder, never in
  silently.

### PD transliterations

- **E. Forrer, *Die Boghazköi-Texte in Umschrift* (1922/1926).**
  Public Domain; on Archive.org. Covers Old-Hittite-era tablets
  only — fine for Illuyanka and Telipinu fragments, not for the
  Kumarbi cycle (first published 1946+).
- **KUB / KBo cuneiform autographs pre-1931.** Public Domain.

### Reference scholarly editions

- **Güterbock, *Kumarbi* (1946).** Published abroad (Zurich/Istanbul):
  copyrighted, URAA-restored.
- **Güterbock, "The Song of Ullikummi", *JCS* 5 (1951) 135–161 and
  6 (1952) 8–42 (also New Haven 1952).** First published in the US;
  no renewal found in the 1978–1981 renewal records (NYPL
  `cce-renewals`, checked 2026-12-19), so US public domain by
  non-renewal. Collation aid only (founder ruling); no open scan
  found yet.
- **Hoffner, *Hittite Myths* (2nd ed., 1998).** Copyrighted.

**Known gap: CTH 789 (Song of Release).** The only open edition
is E. Neu, *StBoT* 32 (1996) — copyrighted. No alternative
identified; the text is BLOCKED until either an open edition
appears or hethport.net adds it.

### Lexical reference

- **HW² — Hethitisches Wörterbuch** (Friedrich-Kammenhuber).
  Copyrighted; partial.
- **CHD — Chicago Hittite Dictionary.** Partial fascicles;
  copyrighted.

## Avestan and Pahlavi (Persian / Zoroastrian)

### Canonical sources

**Geldner, *Avesta, the Sacred Books of the Parsis* (1886–96).**

- **Edition.** The standard critical edition of the Avestan
  scriptures (Yasna including the Gathas, Vendidad, Yashts).
  Three volumes.
- **Licence.** Public Domain everywhere.
- **Practical access.** **avesta.org** (Joseph H. Peterson)
  presents Geldner-based romanized Avestan in HTML; the site
  apparatus carries Peterson's copyright, but a faithful
  transcription of the PD Geldner text is itself PD. For clean
  provenance, key from the Geldner volumes on Archive.org and
  treat avesta.org as a collation aid.
- **TITUS Avestan corpus** is **closed** ("no parts… may be
  republished without prior permission") — reference only.

### PD English translations

- **Darmesteter, *The Zend-Avesta*, SBE 4 (1880) and SBE 23
  (1883).** Public Domain.
- **Mills, *The Zend-Avesta, Part III: the Yasna, Visparad,
  Âfrînagân, Gâhs, and Miscellaneous Fragments*, SBE 31 (1887).**
  Public Domain. The standard PD Gathas translation.
- **West, *Pahlavi Texts*, SBE 5 (1880) + SBE 18, 24, 37, 47.**
  Public Domain. Indian recension of the Bundahishn and other
  Pahlavi texts.

### Pahlavi gaps

The **Greater (Iranian) Bundahishn** and **Selections of
Zadspram** have no openly-licensed machine-readable original. The
PD basis is T. D. Anklesaria's facsimile of MS TD2 (1908). B. T.
Anklesaria's 1956 transcription and 1964 Zadspram edition are
copyrighted. Treat these texts as Pahlavi-pilot work pending
direct transcription from the TD2 facsimile, or wait for an open
edition.

### Refid convention

`VID-{fargard}:{verse}` for Vendidad (e.g. `VID-2:21`).
`YAS-{chapter}:{stanza}` for Yasna, e.g. `YAS-30:3` (Gatha
Ahunavaiti); `YT-{number}:{stanza}` for Yashts (e.g. `YT-19:35`
Zamyad). `BUND-{chapter}:{section}` for Bundahishn.

## Greek (classical)

For the Greek New Testament see the dedicated section above. For
classical Greek mythography, philosophy, and historiography:

### Canonical sources

**Perseus canonical-greekLit + Open Greek and Latin / First1KGreek.**

- **Resource.** TEI XML editions of the major Greek authors at
  <https://github.com/PerseusDL/canonical-greekLit> and
  <https://github.com/OpenGreekAndLatin/First1KGreek>. Direct file
  paths use TLG identifiers, e.g.
  `data/tlg0020/tlg001/tlg0020.tlg001.perseus-grc2.xml` for
  Hesiod's Theogony.
- **Licence.** **CC BY-SA 4.0** (older files CC BY-SA 3.0).
- **Practical access.** Both the Scaife reader
  (<https://scaife.perseus.org/>) and direct raw-XML fetches from
  GitHub. The TEI `<l>` elements carry the canonical line
  numbering.
- **Refid convention.** Line numbers for poetry (`THEO-116`,
  `ERGA-109`); Stephanus pagination for Plato (`TIM-22b`,
  `CRI-113c`); book.chapter.section for prose (Diodorus
  `DIOD-1.10.1`).

### PD print bases

- **Rzach, *Hesiodi Carmina*** (Teubner 1902) for Hesiod.
- **Burnet, *Platonis Opera*** (OCT 1900–1907) for Plato — the
  same text Perseus serves.
- **Allen, *Homeri Opera*** vol. V (OCT 1912) for the Homeric
  Hymns.
- **Vogel, *Diodori Bibliotheca Historica*** (Teubner 1888).
- **Wagner, *Apollodori Bibliotheca*** (Teubner 1894).

### PD English translations

- **Evelyn-White, *Hesiod, the Homeric Hymns and Homerica***
  (Loeb 1914). Public Domain.
- **Jowett, *The Dialogues of Plato*** (1892). Public Domain.
- **Smyth, *Aeschylus*** (Loeb 1926). Public Domain.
- **Frazer, *Apollodorus*** (Loeb 1921). Public Domain.
- **Oldfather, *Diodorus Siculus*** (Loeb vols, 1933+) —
  **copyright not renewed → PD-US**; full text hosted on Bill
  Thayer's LacusCurtius.

### Hellenistic witnesses

- **Berossus, *Babyloniaca*** (fragments via Syncellus and Eusebius).
  Copy text: the oldest witness, Paris, BnF grec 1711 (A, dated 1021),
  the only Greek manuscript of Syncellus' *Chronographia* for these
  excerpts, read from the Gallica images (reading copies only, never
  republished). Dindorf (1829), Müller (FHG II, 1848) and Schoene
  (1875) are PD collation aids; Cory, *Ancient Fragments* (1832), PD
  English reference. The fragments lost in Greek come from the
  Armenian Eusebius through the Latin of Mai & Zohrab (1818), labelled
  translation-only. Still to collate: Eusebius, *Praeparatio
  Evangelica* 9.12, and the Armenian editions. Modern editions
  (Burstein 1978, Verbrugghe-Wickersham 1996, De Breucker in BNJ)
  copyrighted. Published as `berossus-woh` (2026-12-15).
- **Philo of Byblos / Sanchuniathon** (via Eusebius *PE* I.9–10).
  PD Greek: Gifford 1903 (full PE) on Archive.org;
  First1KGreek tlg2018 (CC BY-SA). PD English: Gifford 1903; Cory
  1832.

### Lexical reference

- **LSJ — Liddell-Scott-Jones**, older editions PD; 9th edition
  supplements copyrighted.
- **LSI — Liddell-Scott Intermediate** (1889). Public Domain.

## Coptic (Gnostic / Nag Hammadi)

### Canonical sources

**Coptic Scriptorium corpora.**

- **Resource.** TEI / ANNIS / CoNLL-U annotated Coptic texts;
  CC BY (variable per corpus). Verified usable corpora for the
  Library: `thomas-gospel` (NHC II,2 Gospel of Thomas — Dilley
  edition) and `pistis-sophia` (Askew Codex).
- **Licence.** **CC BY 4.0** for the documents named above (the
  corpora README lists the per-document licence).
- **URL.** <https://github.com/CopticScriptorium/corpora>.
- **Refid convention.** Logion number for Thomas (`THOM-77`);
  Schmidt chapter for Pistis Sophia (`PIST-1:7`); codex
  page.line for other tractates (`AJOH-11:18`).

### PD Coptic editions

- **Schwartze & Petermann, *Pistis Sophia*** (1851) — Coptic with
  Latin translation. Public Domain.
- **C. Schmidt, *Pistis Sophia*** Coptic edition (1925 *Coptica*
  II). PD-US.

### PD English

- **G. R. S. Mead, *Pistis Sophia*** (1921, 2nd ed.). Public
  Domain.
- **Horner, Coptic NT and Pistis Sophia partial translations**
  (1911–1924). Public Domain.

### Tractates with no open Coptic edition

For NHC tractates beyond Thomas and Pistis Sophia (Apocryphon of
John, Hypostasis of the Archons, On the Origin of the World,
Eugnostos / Sophia of Jesus Christ), no openly-licensed Coptic
transcription exists. The standard print editions (Krause-Labib
1962; Till-Schenke 1972; Waldstein-Wisse 1995; Layton 1974;
Bullard 1970) are all copyrighted. The **Marcion project**
(<https://marcion.sourceforge.net/>, GPL v2) collates from these
prints — usable as a working aid but the transcriptions of
*reconstructed* passages carry residual edition rights.
Translator posture: transcribe from the facsimile codex images,
treat Marcion as collation.

**Manichaean Psalm-book (Medinet Madi).** Allberry's 1938 edition is under US copyright (URAA restoration) until the end of 2033, and the available scans are lending-only.
BLOCKED; the Manichaean pilot uses the Chinese Hymnscroll (see [Classical Chinese](#classical-chinese-manichaean-cheondogyo-korean)).

### Lexical reference

- **Crum, *A Coptic Dictionary*** (Oxford 1939). PD-US; the
  standard for Sahidic.

## Old Church Slavonic (Slavic apocrypha)

**2 Enoch, the Apocalypse of Abraham, and related material.**

- **Sokolov, *Slavonic Book of Enoch* / *Книга тайн Еноха***
  (Moscow 1910, posthumous edited by Speranskij). Public Domain;
  scans via Archive.org and national libraries.
- **Popov 1880** (earlier Slavonic edition). Public Domain.
- **Sreznevsky / Tikhonravov** Slavonic editions of the
  Apocalypse of Abraham. Public Domain (verification per scan
  pending).
- **Charles & Morfill, *The Book of the Secrets of Enoch*** (1896)
  and **Forbes-Charles, APOT vol. II** (1913). Public Domain
  English.
- **Box, *The Apocalypse of Abraham*** (SPCK 1918). Public
  Domain.

Refid convention: `2EN-{chapter}:{verse}` (declare long vs. short
recension per verse), `APAB-{chapter}:{verse}`.

## Persian and Arabic (Bahá'í)

### Canonical sources

The Bahá'í scriptural corpus — Bahá'u'lláh (d. 1892), the Báb
(d. 1850), 'Abdu'l-Bahá (d. 1921) — is fully PD by author-death
calculation. The **Bahá'í World Centre's authorised English
translations are copyrighted**; the Persian and Arabic originals
are not.

- **H-Bahai** (Michigan State University, H-Net) hosts scans of
  19th-/early-20th-century lithographs and the INBA (Iran
  National Bahá'í Archives) facsimile series. <https://www.h-net.org/~bahai/>
- **Afnan Library** hosts the digitised INBA series.
  <https://afnanlibrary.org/inba/>
- **Ocean of Lights** hosts machine-readable originals alongside
  provisional translations. <https://oceanoflights.org/>
- **bahai-library.com** hosts originals and the multilinear
  Aqdas project.
- The Bahá'í Reference Library (bahai.org/library) carries PDF
  downloads of the BWC's typeset Arabic and Persian editions, but
  the BWC asserts copyright over its typesetting / compilation —
  practical posture: **transcribe from PD lithographs / INBA
  facsimiles, treat the BWC e-texts as collation aid only**.

### Arabic printings used so far

The **Tablet of the Universe** (`tablet-of-the-universe-woh`) shows the pattern for an Arabic tablet of 'Abdu'l-Bahá.

- **Copy text.** *Makátíb-i 'Abdu'l-Bahá*, vol. 1 (Cairo: Maṭbaʿat Kurdistán al-ʿIlmiyya, 1910), pp. 23–31.
  The facsimile page images are on the Bahá'í Reference Library (old site), `reference.bahai.org/fa/t/ab/MA1/`.
- **Collation witness.** The Tehran 1908 calligraphic lithograph by 'Alí Akbar Mílání (*Majmū'ih-'i Mubārakih*), on H-Bahai: <https://www.h-net.org/~bahai/areprint/ab/M-R/M/milani/>.
- **Third witness (not yet collated).** INBA 55 and 59, digitised on H-Bahai and the Afnan Library.
- **Licence.** 'Abdu'l-Bahá died in 1921; the Cairo printing is PD in Egypt (life+50) and in the US (published before 1931).
  The Reference Library's terms (non-commercial, no modification) govern its site content.
  The page images are a slavish reproduction of a PD printing, and the project publishes only its own transcription.
  The Reference Library's typed e-text of the same volume was a collation aid; several of its slips were corrected from the facsimile.
- **Refid convention.** `LAWH-{chapter}:{n}`, e.g. `LAWH-1:16`.

### Licence posture

The underlying words are PD by author-death calculation. The BWC's
copyright claim attaches to its editions, not to the underlying
text. The acquisition program's practical rule: prefer the
lithograph-derived transcriptions for clean CC0 provenance.

### Sensitivity

The Bahá'í community is textually meticulous and the BWC's
authorised translations are considered authoritative within the
faith. WoH translations are unofficial, independent of the
authorised renderings, and stated as such in the methodology note
of every Bahá'í book.

### Refid convention

Aphoristic works number serially: `HWA-{n}` for the Arabic Hidden
Words, `HWP-{n}` for the Persian Hidden Words. Treatises use
paragraph numbering: `IQAN-1:13`.

## Vietnamese (Caodai)

**Đạo Cao Đài canonical texts.**

- **Copy source: the early Saigon prints at the BnF.**
  The Bibliothèque nationale de France holds the Indochina legal-deposit copies of the early Caodai prints, digitised on Gallica.
  The BnF rights field for these items reads "Public domain".
  - Thánh Ngôn Hiệp Tuyển, Bổn thứ nhứt (Imprimerie Tam-Thanh, Saigon, 1928), BnF 8-INDOCH-808, `ark:/12148/bpt6k4229235h`.
  - Pháp Chánh Truyền chú-giải, second printing (Imprimerie Đức-Lưu-Phương, Saigon, 1932), BnF 8-INDOCH-1772, `ark:/12148/bpt6k42326832`; the copy carries a Dépôt légal Indochine stamp.
  BnF reuse conditions (free non-commercial, fee for commercial) attach to the images, which the project does not republish.
- **daotam.info.** The diaspora archive hosts machine-readable Vietnamese of Thánh Ngôn Hiệp Tuyển (both volumes), Pháp Chánh Truyền, Tân Luật, Kinh Thiên Đạo và Thế Đạo and Con Đường Thiêng Liêng Hằng Sống.
  Its e-texts follow later editions.
  In the first chapter of Thánh Ngôn Hiệp Tuyển, the 1928 print differs from the e-text in 102 of 111 verses.
  Treat daotam.info as a secondary witness and a finding aid, never as the copy source.
  <https://www.daotam.info/>
- **Licence.**
  Vietnam: a collective work of the Hội Thánh is out of term 75 years after publication; read as the work of the mediums and compilers (d. 1929, 1934, 1959), life+50 expired by 31 Dec 2009 at the latest.
  US: the 1928 volume is PD since 1 Jan 2024.
  A text first printed in 1932 can stay under US copyright (URAA restoration) until the end of 2027.
  For that reason `phap-chanh-truyen-woh` is translated from the 1932 printing but held out of the public repositories until 2028-01-01 (`publishNotBefore` in `catalog.json`).
  The 1928 first printing of the Pháp Chánh Truyền, inside Thánh Ngôn Hiệp Tuyển Bổn thứ nhứt, has a different wording; it is kept as a witness file.
  Vol. 2 of Thánh Ngôn Hiệp Tuyển (1963) and post-1948 Phạm Công Tắc material carry a more complex status and are flagged per book.
- **Refid convention.** `TNHT-{vol}:{n}` for Thánh Ngôn Hiệp Tuyển, where `n` numbers the paragraph of the message and the date appears in `source.messages` metadata; `PCT-{chapter}:{n}` for the Pháp Chánh Truyền.

## Japanese (Oomoto, Tenrikyō, Shintō)

### National Diet Library scans

The **NDL Digital Collections** (<https://dl.ndl.go.jp/>) mark many prewar prints with the Public Domain Mark and serve the page images over IIIF.
This is the copy source for the Japanese books opened in the 2026-11 round.

- **Ofudesaki** (`ofudesaki-woh`, Tenrikyō).
  The 1929 typeset edition by the 天理教教義及史料集成部, NDL pid 1030406.
  Nakayama Miki died in 1887.
  The edition is a corporate work; its Japanese term (50 years from publication) expired in 1979, and it is PD in the US since 1 Jan 2025.
  The ja.wikisource text served as a typing base and was corrected verse by verse against the scan.
  Refid: `OFUDE-{part}:{verse}`, e.g. `OFUDE-6:31`.
- **Kojiki** (`kojiki-woh`, Shintō).
  古事記 in 國史大系 vol. 7 (経済雑誌社, Tokyo 1898), NDL pid 991097.
  The text dates from 712; the series editor died in 1905; the print is PD in Japan and the US.
  The text is Old Japanese in hybrid kanbun with man'yōgana, stored under `ja`.
  Sections follow Chamberlain's 1882 numbering.
  zh.wikisource was a cross-check only.
  Refid: `KOJ-{section}:{clause}`, e.g. `KOJ-1:5`.

### Oomoto: reikaimonogatari.net

**Oomoto Shin'yu (大本神諭) and Reikai Monogatari (霊界物語).**

- **Resource.** **reikaimonogatari.net** — the de-facto open
  corpus, maintained by researcher Iizuka Hiroaki. Full text of
  the Oomoto Shin'yu (index `obc=os`) and all 81 volumes of the
  Reikai Monogatari, with bulk downloads.
- **Licence.** Japan: life+50 for authors who died before 1968.
  Deguchi Nao (d. 1918) and Deguchi Onisaburō (d. 1948) are both
  fully PD in Japan. **US URAA caveat:** Reikai Monogatari
  volumes published 1929–34 do not enter the US PD until
  ~2025–2030 on a rolling 95-year schedule; sequence US-hosted
  publication accordingly.
- **Posture.** Under the print-first rule, a new Oomoto book should look for an NDL scan of a PD print first and use reikaimonogatari.net to collate.
- **URL.** <https://reikaimonogatari.net/> /
  <https://reikaimonogatari.net/dl.php> (bulk).
- **Refid convention.** `OSHIN-{year}:{n}` for dated Shin'yu
  oracles, `RM-{volume}:{chapter}:{n}` for Reikai Monogatari.

## Classical Chinese (Manichaean, Cheondogyo, Korean)

Language code `lzh`, added to `catalog.json.languageCodes` in 2026-11.
Three books use it.

### Taishō Tripiṭaka (Manichaean)

- **Chinese Manichaean Hymnscroll** (`manichaean-hymnscroll-woh`).
  摩尼教下部讚, British Library S.2659 (Dunhuang, Tang), in the edition of 大正新脩大藏經 vol. 54, no. 2140 (Tokyo 1928), pp. 1274b–1275b.
- **Access.** The archive.org item `taisho-tripitaka` holds high-resolution page images of every volume.
  Transcribe from the leaves; cite the printed page and column.
- **Licence.** The editors Takakusu Junjirō (d. 1945) and Watanabe Kaigyoku (d. 1933) are out of term in Japan; the 1928 volume is PD in the US since 1 Jan 2024.
- **CBETA** (T54n2140) is "available for non-commercial use": collation only.
- **Refid.** `MHYM-{hymn}:{couplet}`, e.g. `MHYM-1:53`.

### Korean woodblock prints

Korean classical texts are printed in Classical Chinese.
The copy sources are woodblock prints whose facsimiles are on **Wikimedia Commons**, uploaded from Korean national collections.

- **Donggyeong Daejeon** (`donggyeong-daejeon-woh`, Cheondogyo).
  The 1883 Gyeongju woodblock edition, from the National Assembly Library copy (call no. 279.51 ㄷ328), on Commons as `동경대전(東經大全) - 1.pdf` with the PD-South Korea tag.
  The Commons files from the National Library of Korea are a later edition with a different layout; they were compared but are not the copy text.
  zh.wikisource (the 1888 text) is a cross-check only.
- **Samguk yusa** (`samguk-yusa-woh`, Korean myth).
  The 1512 Gyeongju re-cut woodblock, Kyujanggak copy (National Treasure 306-2), imaged by the National Institute of Korean History and on Commons as `三國遺事 卷第一 1512年 奎章閣本.pdf`.
  zh.wikisource Page: transcriptions of the same PDF (CC BY-SA) are a cross-check only.
- **Licence.** Korea: authors and editors who died before 1963 were out of term under life+50 before the 2013 extension, which does not revive expired terms.
  Choe Je-u (d. 1864), Choe Si-hyeong (d. 1898) and Iryeon (d. 1289) all qualify.
  US: published before 1930.
- **Blocked.** The Daesoon Jeongyeong (Daesoon Jinrihoe) is not PD in Korea until 2038.
- **Conventions.** Romanization plus hanja without brackets ("Hwanung 桓雄"); the printed glyph is encoded exactly (Samguk yusa 桓囯, U+56EF).
- **Refid.** `DGDJ-{chapter}:{n}`, `SGYS-{chapter}:{n}`.

## Prakrit (Jain)

Language code `pka` (Ardhamāgadhī Prakrit), added in 2026-11.

- **Kalpa Sūtra** (`kalpa-sutra-woh`).
  Hermann Jacobi (ed.), *The Kalpasûtra of Bhadrabâhu* (Leipzig: Brockhaus for the DMG, 1879), Jinacaritra pp. 33–41.
- **Access.** Two scans of the same edition.
  The archive.org copy (`kalpasutraofbhadrabahuhermannjacobi1879_202003_687_P`) is the transcription base.
  The Wellcome Collection copy (b30094483, IIIF) served for the independent second read.
  The archive.org OCR (run as Sanskrit on a romanized text) is unusable; transcribe by hand.
- **Licence.** Jacobi died in 1937: PD in Germany since 2008 (70 p.m.a.); published 1879: PD in the US.
- **Conventions.** Jacobi's romanization as printed (â î û, ṃ, retroflex dots); his sūtra numbering, with the opening homage as `0`.
- **Refid.** `KALPA-{chapter}:{sūtra}`, e.g. `KALPA-1:0` for the homage.

## Pāli (Buddhist)

Language code `pli` (Pāli), added in 2026-12.

- **Aggañña Sutta** (`agganna-sutta-woh`).
  J. Estlin Carpenter (ed.), *The Dīgha Nikāya*, vol. III (London: Pali Text Society, 1911), pp. 80–98.
- **Access.** The Digital Library of India scan on archive.org (`in.ernet.dli.2015.47710`; PDF pages 91–109 = printed pp. 80–98), rendered at 300 dpi.
  Its OCR has no diacritics: use it only to find pages, and transcribe by hand.
  Two readers transcribe blind (one front to back, one back to front); diff the readings and settle every disagreement on the image.
- **Not a copy source.** The SuttaCentral Mahāsaṅgīti root text: its licence (inherited from the Dhamma Society edition) is unconfirmed.
  It serves as a collation witness (`collation-ms-1.txt`). SuttaCentral's translations are CC0 and can serve as references.
- **Licence.** Carpenter died in 1927: PD in the UK since 1998 (70 p.m.a.); published 1911: PD in the US.
  Rhys Davids, *Dialogues of the Buddha* III (1921) is the public-domain reference translation.
- **Conventions.** Carpenter's romanization as printed (ṃ for the niggahīta, â î û for sandhi contraction); the PTS § numbers, which are also SuttaCentral's; the opening formula is `0`.
- **Refid.** `AGG-WOH-{chapter}:{§}`, e.g. `AGG-WOH-1:10`.

## Sanskrit (Vedic / Indic)

Language code `sa` (Vedic Sanskrit), added in 2026-12.
Under the oldest-witness rule the copy text is the oldest reachable witness.
No imaged, public-domain accented manuscript of these passages was reachable (open check: Penn Ms. Coll. 390; BORI Pune), so each text is taken from its **first printing**, read from the page images.

- **Rig Veda, four hymns** (`rig-veda-selections-woh`).
  - RV 1.164: F. Max Müller (ed.), *Rig-Veda-Sanhita*, vol. II (London 1854), pp. 247–290, the editio princeps; Wellcome Collection scan on archive.org (`b30094306_0002`, read through the IIIF endpoint: direct page downloads came back truncated).
    Devanāgarī with the svara marks (anudātta bar U+0952, svarita stroke U+0951); Müller's padapāṭha is recorded per ṛc as a second witness.
  - RV 10.90, 10.121, 10.129: Th. Aufrecht, *Die Hymnen des Rigveda*, Indische Studien VII (Berlin 1863), the first printing of maṇḍala 10 (`india.history.resource.111307`).
    Aufrecht's romanization as printed: ç ś, sh ṣ, ṛi ṛ, jn jñ, circumflex for a long vowel (â), ấ for an accented long vowel; ñ before g and word-finally, ṅ for the anusvāra before a sibilant.
  - Refid `RVSEL-WOH-{hymn 1–4}:{ṛc}`, with `stdRef` `RV {maṇḍala}.{sūkta}.{ṛc}`.
- **Śatapatha Brāhmaṇa 1.8.1.1–11** (`shatapatha-flood-woh`).
  A. Weber (ed.), *The Çatapatha-Brâhmaṇa in the Mâdhyandina-Çâkhâ* (Berlin 1855), pp. 75–76, read from two scans (`india.history.resource.52798`, `in.ernet.dli.2015.283077`).
  The accents are encoded by a memo kept with the book (`work/sb-accent-memo.md`): single stroke U+0952, double stroke U+0347, dot signs U+1CDF, nasal ꣳ U+A8F3.
  Weber's "Various readings and corrections of the press" (pp. 129–134) records manuscript readings and his conjectures; check it for any doubtful word.
  Refid `SBFL-WOH-1:{kaṇḍikā}`, with `stdRef` `ŚB 1.8.1.{kaṇḍikā}`.
- **Method.** Two blind readers (one in reverse order), a diff after folding encoding conventions, a referee settling every disagreement on the image, and a second image check of any reading the Translator queries.
  Transliteration (`translit`) is generated by `scripts/sanskrit_translit.py`: unaccented IAST from the Devanāgarī, accented IAST from Aufrecht's romanization.

Other sources:

- **VedaWeb** (Universität zu Köln) — TEI dataset of the Rig
  Veda with per-version CC licences declared in the teiHeader.
  <https://vedaweb.uni-koeln.de/>; data on Zenodo DOI 4601264.
  Verify per-version licence before ingest.
- **Aufrecht, *Die Hymnen des Rigveda*** (1st ed. 1861–63, in Indische Studien VI–VII; 2nd ed. 1877).
  Romanized Saṃhitā text; Public Domain everywhere. Use the first edition as copy text, the second for collation.
- **Griffith, *The Hymns of the Ṛgveda*** (1889–92). Public
  Domain English. sacred-texts refuses scripted access; use Wikisource (`The Hymns of the Rigveda/Book N/Hymn M`) or the library's `rig-veda-book-10`.
- **Eggeling, *The Śatapatha-Brāhmaṇa*** SBE 12, 26, 41, 43, 44
  (1882–1900). Public Domain. The archive.org OCR of SBE 12 (`satapathabrhma01eggeuoft`) is usable for the English.
- **Telang, *The Bhagavadgītā*** SBE 8 (1882) and **Arnold, *The
  Song Celestial*** (1885). Public Domain.
- **GRETIL** (Göttingen) hosts many Sanskrit e-texts but has no
  uniform licence — verify per file. The Mahābhārata electronic
  text (Tokunaga / Smith) is "free for scholarly, non-commercial
  use" — **not** CC0-ingestable; the project's Sanskrit work
  uses targeted Rig Veda + Śatapatha Brāhmaṇa selections only.

Refid convention: `RV-{maṇḍala}.{sūkta}:{ṛc}` (e.g.
`RV-10.129:4`); `BG-{chapter}:{śloka}`; `SB-{kāṇḍa}.{prapāṭhaka}.{brāhmaṇa}.{kaṇḍikā}`.

## Akkadian (extension)

Beyond the canonical Akkadian sources already documented above
(CDLI, ETCSL, ORACC), the **electronic Babylonian Library (eBL)**
at LMU Munich provides full critical editions of every Akkadian
epic on the project's queue — Atrahasis (L.1.1), Enuma Elish
(L.1.2), Erra and Ishum (L.1.5), Descent of Ishtar (L.1.8), Etana
(L.1.9), Anzu (L.1.10).

- **Licence.** **CC BY-NC-SA 4.0** (stated on the eBL "About → Library" page).
  Collation aid and source of the modern line numbering and manuscript lists only;
  no eBL reading is copied into a CC0 book. (Atrahasis names eBL as a collation aid,
  not reproduced.)
- **URL.** <https://www.ebl.lmu.de/>
- **Companion:** **SEAL — Sources of Early Akkadian Literature**
  (Hebrew University; <https://seal.huji.ac.il/>), **CC BY-NC-ND**;
  reference / collation only.

Refid convention follows the eBL line numbering, which itself
matches the established Lambert-Millard (Atrahasis), Lambert
(Anzu / Erra), Foster anthology line numbers per text. Tablet
roman numerals + line: `ATRA-I:1`, `ENUM-WOH-IV:18`.

### Enūma eliš from the oldest tablets (`enuma-elish-woh`)

Under the oldest-witness rule each line is read from the oldest tablet that preserves it and has a public-domain publication:

- **Hand copies.** L. W. King, *Cuneiform Texts* 13 (1901), pls. 14–25 (Nineveh K.5420c, K.3437+Rm.641, K.3567+K.8588, K.8526, K.12000b; Borsippa BM 93016) — archive.org `cuneiform-texts-from-babylonian-tablets-c.-in-the-british-museum.-part-xiii`; the IIIF server fails for this item, so download the JPEG 2000 zip and decode with `sips` (plate N = leaf N+5). E. Ebeling, *KAR* I (1919), no. 164 = VAT 9676 (Aššur), pp. 285–289 = leaves 291–295; II no. 356. King 1902 vol. II pls. XXXV–XXXVII (BM 92629, Sippar) = leaves 88, 90, 92.
- **Reading aids.** King 1902 vol. I and Langdon 1923 (both PD) transliterate the same tablets; their composites print signs the copy-text tablet lacks — those are gaps or labelled fills, never copy text.
- **Manuscript facts** (which tablet preserves which line, period, findspot) come from eBL's manuscript lists; facts, not text.
- **Method (founder ruling 2026-12-02): witness-filtered, labelled.** Two blind readers and referees read each line's structure from the hand copy (preserved, broken, damaged signs; sign count; spelling and logograms); the sign values follow King/Langdon on the same tablet, checked against the copy. The readers could not identify every sign independently at the scans' resolution, and the source files say so.
- **Notation.** `[...]` broken, `⸢ ⸣` damaged, `x` unread; fills per line in `fills` with their witness, `[word]` in the English; `attestation_line` per line; `older_witness_unreachable` for equally old or older tablets not in the public domain (Sultantepe, *STT* 1957; VAT 10579, *LKA* 1953).
- **Pitfall.** eBL lists K.3437 for IV:93–129, but King's 1901 copy ends at IV:119 (later joins); IV:120–146 therefore rest on BM 93016.

**Tablet I (round 2026-12).** The oldest copies with public-domain publications are the Aššur tablets in Ebeling's *KAR* (nos. 117, 118, 162, 163, 313, 314, 315, 317; *KAR* I–II, archive.org `keilschrifttexte-aus-assur-religiosen-inhalts-*`), the Nineveh fragments in *CT* 13 pls. 1–3, 12 and 31 and in King 1902 I pp. 183, 185, and the Kiš tablet Ashm 1924.790 in Langdon, *OECT* 6 (1927) pls. XXXI–XXXV (archive.org `babylonianpenite0000lang`). Luckenbill, *AJSL* 38 (1921) transliterates the Aššur copies and is a reading aid on the same footing as King and Langdon.

- **Copy-text order (founder rulings D-I.1–3).** Within the Neo-Assyrian stratum the Aššur copies come first. A Neo-Babylonian copy text is used only where no older tablet has a public-domain copy. A line whose copy-text tablet keeps any sign is primary or primary-with-fills, never fill-only. Fills come from at most one period later.
- **Recension.** The Aššur copies write AN.ŠAR₂ (Aššur) where the Babylonian recension has Marduk. The copy text is translated as written, and the substitution is explained in a note.
- **Line offsets.** King 1902 = modern for I:1–58; from his l. 83, modern = King + 20. Langdon 1923 = modern for I:1–105; from his l. 107, modern = Langdon + 1. *KAR* 163 obv. n = I:(15+n); *KAR* 118 (Ebeling) n = I:(n+1); K.3938 row n = I:(32+n).
- **Pitfalls.** K.8524 carries I:128–138, not the rows a quick count suggests. Langdon's "106a" is not modern 107: on *OECT* 6 pl. XXXIV the row printed "106ᵇ" is I:106 and the row printed "107" is I:107. The 81-7-27,80 strip is mid-line, so its signs are not line openings.

### Etana from the oldest tablets (`etana-woh`)

The oldest witness is the Old Babylonian **Morgan tablet**, MLC 1363 (Yale; CDLI P363405). Round 1 (2026-12) translates the whole tablet, 53 lines. Rounds 2 and 3 add the Susa tablet and the oldest witnesses of the two later versions, which hold the eagle's flight.

- **Copy text.** J. Novotny's transliteration on Oracc, project `cams/etana` (The Standard Babylonian Etana Epic, SAACT 2), which states "This data is released under the CC0 license". It is used unchanged. The project's JSON export (`https://oracc.museum.upenn.edu/json/cams-etana.zip`) holds every tablet of the composition; P363405 is the Morgan tablet. Line labels follow Oracc: `o i 1–15`, `o ii 1–13`, `r v 1′–17′` (no 10′), `r vi 1′–9′`.
- **Check on the hand copy.** A. T. Clay, *Yale Oriental Series, Researches* 5/3 (1922), pl. III (hand copy) and pl. VII (photographs), PD. Two blind checkers compared each line with the copy and a referee settled the differences. Clay's columns run I = 1–15, II = 16–28, V = 29–44, VI = 45–53 in his own numbering. Where the copy shows signs the edition does not read, the notes say so and the English shows a gap. Each line carries `witness_primary`, `copy_check` and `earlier_editions`.
- **Earlier editions in the notes.** V. Scheil, *Recueil de travaux* 23 (1901), 18–22 (archive.org `recueildetravaux23masp`), and Clay 1922, p. 37. Both transliterate only col. I, the beginning of col. II and col. VI, which is why the Oracc edition is the copy text.
- **Later versions.** Cited in notes for comparison only, each with tablet and line (K 2606, Berkshire Museum 7.6, VAT 10529, from the same Oracc export); nothing is restored from them.
- **Refid convention.** `ETANA-WOH-OBM:{side}.{col}.{line}`, e.g. `ETANA-WOH-OBM:r.vi.6'`; later rounds add a witness code per tablet.
- **The Susa tablet (round 2, 2026-12).** Sb 9469 (Louvre) is in the same Oracc export as **X000001** ("Susa Tablet"; not under its museum number or CDLI P495757), 48 lines, `o 1–24`, `r 1′–24′`; it is chapter 2, refIds `ETANA-WOH-OBS:{side}.{line}`. The only drawing is V. Scheil, *Revue d'assyriologie* 24 (1927), 103–107, copy on p. 106 (PD); a scan of the article was found as a third-party PDF (samorini.it), used as a working image only. CDLI has no image, HathiTrust's run of RA stops at 1925, Gallica did not answer, and JSTOR is closed. Scheil numbers the lines as Oracc does.
- **Convention (founder ruling 2026-12-16).** One sign lost inside a word that the same tablet fixes (Susa o 5, r 24′) is translated with "(?)"; the transliteration keeps `[x]`. Otherwise gaps stay gaps.
- **The Middle Assyrian tablets (round 3, 2026-12).** VAT 10291, Ist A 142 and VAT 10137 from Aššur are Oracc **X000003–X000005** (Ist A 142 is also CDLI **P413918**, = LKA 14, with no image). Chapter 3, 99 lines, refIds `ETANA-WOH-MA1/MA2/MA3:{side}.{line}`. They hold the rescue from the pit, a broken dialogue and Etana's dreams; **only VAT 10137 col. ii′ (18 broken lines) keeps the Middle Assyrian ascent**, and it parallels the *second* Standard Babylonian ascent. The only hand copy is E. Ebeling, *AfO* 14 (1941), pls. 9–10, still in copyright in the US and not found online, so every line is published labelled `unchecked-no-image` (founder ruling 2026-12-16). VAT 10137 col. i′ fills gaps in Ist A 142 rev. v; the English it supplies is shown in `[ ]`.
- **Standard Babylonian Tablet III (round 3, 2026-12).** The Nineveh tablets K 3651 + K 8578, 1879-07-08, 43, Rm 522, K 19530 + Rm 2, 454 + 1879-07-08, 180, K 8563, 1882-03-23, 6 and the K 2606 catchline: chapter 4, 130 lines, refIds `ETANA-WOH-SB{N,H,O,M,K,C,A}:{side}.{line}`. Hand copies: R. F. Harper, *Beiträge zur Assyriologie* 2 (1894), copies pp. 439–463, photographs pp. 503–510 (PD). The archive.org scan has blank plates; the **MDZ scan `bsb11541647`** (the 1968 photographic reprint) has every plate. Harper's "Obv." and "Rev." of K 19530 + Rm 2, 454+ are Oracc's r? and o? (his sides are reversed); his line n on that face = r? (n−6)′. Two blind checkers and a referee: 78 lines confirmed, 60 with notes, 32 on photographs alone (British Museum, via CDLI) too unclear to read, which are labelled unchecked, as are 11 lines with no image. L. W. King, *First Steps in Assyrian* (1898), 200–204, serves as the earlier English edition in the notes.
- **Conventions (founder rulings 2026-12-16/19).** No fills across versions: each version is translated from its own tablets, the others are quoted in notes. Fills within a version are bracketed whole words. In a checked line, a word whose identity rests on unchecked signs takes "(?)". A word that cannot be identified may stand in transliteration (*irtaḫi(?)*, SBM r? 17′). The one-lost-sign rule stays strict: a word the same tablet does not fix elsewhere is a gap, with the probable word in the note (SBH r 6′ *ṭupšarrūti*).
- **Open checks.** A high-resolution photograph of the Morgan tablet's reverse (r v 14′, blank on the copy); a photograph of the Susa tablet; a copy of the Middle Assyrian tablets (Ebeling 1941); better photographs of 1882-03-23, 6, 1879-07-08, 43 rev. and K 19530; collation of SBM r? 27′ and r? 32′; an Assyriologist's review.

## Egyptian (extension)

Beyond the PD basis (Sethe, Naville, Budge) already documented:

- **Thesaurus Linguae Aegyptiae (TLA).** The site itself is
  partially restricted (no full sub-corpora reuse). But **TLA
  publishes raw-data corpus dumps on HuggingFace under
  CC BY-SA 4.0** —
  `thesaurus-linguae-aegyptiae/tla-Earlier_Egyptian_original-v18-premium`
  and sibling datasets, with lemmatised transliteration and
  German translation. This is the open Egyptian pipeline.
- **Coffin Texts.** A. de Buck, OIP 34–87 (1935–1961) — free PDFs
  from ISAC (isac.uchicago.edu) but **copyright Univ. of
  Chicago**; treat as gratis reference only. TLA HF dump
  covers many CT spells under CC BY-SA.

Refid convention: `PT-{utterance}:{line}` for Pyramid Texts
(`PT-261:1`); `BD-{spell}:{line}` for the Book of the Dead;
`CT-{spell}:{line}` for the Coffin Texts. The Book of the Heavenly
Cow uses project sense units, `BHC-WOH-{chapter}:{n}`, with each unit
carrying its Seti I column numbers and Tutankhamun shrine column ids.

Before relying on the TLA licence statements above, a person should
re-check them against the TLA's current terms; the Heavenly Cow work
did not use the TLA at all.

### Book of the Heavenly Cow from the oldest witness (`book-of-the-heavenly-cow-woh`)

- **Oldest witness.** Tutankhamun's outermost shrine (Carter 207, JE 60664), interior south side and west end. Read from Harry Burton's photographs, Griffith Institute TAA i.3.24.26–37. The photographs are © Griffith Institute and not open; the project publishes only its own transliteration and translation, never the images, and sent the Institute a courtesy notice. The shrine lacks most of the destruction narrative.
- **Fill witness.** Seti I, KV 17, read from two independent nineteenth-century copies: Lefébure, *Le tombeau de Séti Ier* (1886) pls. XV–XVIII (copy text; column numbers printed under the columns) and Naville, *TSBA* 4 (1876) from his squeezes (archive.org `transactions04soci`, second witness; Naville filled cols 58–62 from Mills's squeezes). In the one Lefébure scan available, cols 6, 36, 79 and 80 are lost in the gutter; Naville is the reading witness there.
- **Sign aids.** Budge, *Legends of the Gods* (1912; archive.org `egyptianliteratu0001eawa`) prints the Lefébure text in type, and Budge, *Gods of the Egyptians* I (1904) pp. 388–402 transliterates the destruction episode. Every sign is confirmed on the plate; where Budge differs, the plate wins.
- **Not used.** The TLA, Piankoff, Hornung, Maystre, Guilhou, Lichtheim and Wente (closed licences, or modern editions that would defeat the blind read).
- **Source type** `egyptian-transliteration-from-pd-facsimile`: Leiden Unified Transliteration, Gardiner codes for the sign layer, shrine primary where it has the passage, Seti fills labelled per unit.


## Aramaic (Zohar)

### Zohar from the oldest reachable witness (`zohar-woh`)

- **Copy text.** Toronto, Thomas Fisher Rare Book Library, Friedberg MSS 5-015 (early 15th c., Shabtai Balbo of Candia). IIIF manifest `https://iiif.library.utoronto.ca/presentation/v2/fisher2:115/manifest`; the Idra Rabba §§1–71 is on fols. 263v–266v (canvases F4131_0534–0540). The manifest states no licence; the project publishes its own diplomatic transcription only and sent the Library a courtesy notice.
- **Older witnesses (open checks).** Paris, BnF héb. 839 (14th c.) has the Idra at fols. 152r–189r but is incomplete for §§1–71 and opens differently; its images were not reachable. Escorial G-I-15 is not online.
- **Collation.** The Mantua first printing (1558–60), vol. III 127b–131a (archive.org `seferhazoharalha358800`; a-side page N = 2f+2), and Vat. ebr. 186 fols. 122r–123r (DigiVatLib; "Images Copyright BAV"; collation only).
- **Not copy text.** Sefaria's "Vocalized Zohar, Israel 2013" has an unknown licence; it was used only to place the Sulam paragraph boundaries on the manuscript. The Sefaria Community Translation (CC0) covers only §§54–56 of this stretch. The Soncino translation is consult-only.
- **Reference translations (PD).** Mathers, *The Kabbalah Unveiled* (1887; from Knorr's Latin, not the Aramaic) and de Pauly, *Sepher ha-Zohar* V (1911) pp. 331–344. Both are aids, not authorities.
- **Units and refId.** The Sulam paragraph is the citation grid (the Sulam text is not used): `ZHR-WOH-{chapter}:{§}`, with the manuscript folio as locator and the Mantua daf as a concordance. The Mantua §1 opens with the printer's note (אמר אברהם המגיה …), which no manuscript has; the manuscript §1 begins at תניא אר"ש.
- **Notation.** Unpointed, letters as written; `|` line end, `‖` page turn, `∴` the scribe's divine-name sign; later-hand margins kept apart as marginalia.

## Source file format

All source files in `data-library/{book-slug}/source-{lang}-{N}.json`
follow this schema:

```json
{
  "schemaVersion": 2,
  "bookSlug": "<book slug>",
  "chapter": <number>,
  "source": {
    "type": "<masoretic-text | greek-critical | akkadian-transliteration | sumerian-etcsl | sumerian-composite | arabic-uthmanic | egyptian-hieroglyphic | ugaritic-alphabetic-cuneiform-best-effort-reconstruction | hittite-transliteration | avestan-transliteration | pahlavi-transcription | coptic-sahidic | persian-lithograph | arabic-lithograph | vietnamese-print | japanese-print | classical-chinese-woodblock-transcription | prakrit-ardhamagadhi-romanized-edition | sanskrit-samhita | slavonic-edition | english-pd-edition | ...>",
    "versionTitle": "<canonical name of the edition>",
    "license": "<Public Domain | CC0 | CC-BY-SA | ...>",
    "versionSource": "<canonical URL of the edition>",
    "fetchedFrom": "<where the project actually pulled it from>",
    "fetchedAt": "<ISO date>"
  },
  "verses": [
    {
      "n": 1,
      "refId": "<CODE>-<chapter>:<verse>",
      "<lang>": "<source-language verbatim>"
    }
  ]
}
```

The source file is **immutable** once committed. If the underlying
edition is updated (rare), a new source file is created with a
new fetch date; the prior file is preserved.

`{lang}` in the verse object is the ISO 639-1 / -3 code:

| Code | Language |
|---|---|
| `he` | Hebrew |
| `grc` | Ancient Greek |
| `akk` | Akkadian |
| `sux` | Sumerian |
| `arb` / `ar` | Arabic |
| `egy` | Egyptian |
| `gez` | Ge'ez (Ethiopic) |
| `uga` | Ugaritic |
| `hit` | Hittite |
| `ave` | Avestan |
| `pal` | Pahlavi |
| `cop` | Coptic |
| `chu` | Old Church Slavonic |
| `fa` | Persian |
| `vi` | Vietnamese |
| `ja` | Japanese (also Old Japanese kanbun) |
| `lzh` | Classical Chinese |
| `sa` | Sanskrit |
| `pka` | Ardhamāgadhī Prakrit |
| `la` | Latin |
| `syc` | Syriac |

## Acquisition checklist (per new book)

Before starting a new WoH Translation book:

- [ ] Identify the canonical Public Domain or
      project-cleared-licence edition.
- [ ] Verify the licence in writing; record it in the source
      file's `source.license` field.
- [ ] Identify the reference PD English translation the
      Translator agent will fall back to.
- [ ] Confirm the refId convention with the project (book code,
      verse numbering).
- [ ] Pull the first chapter's source text into
      `data-library/{book-slug}/source-{lang}-1.json`.
      For a print-based source, transcribe by hand from the page images; an e-text may only be a collation aid.
- [ ] Have a second reader check the transcription against the scan, and record it in `source.verificationStatus`.
- [ ] Verify the source file round-trips: re-fetch from the
      canonical URL and confirm the text matches.
- [ ] Scaffold `_meta.json` with the book metadata.

Only then is the project ready to invoke the Translator agent.
