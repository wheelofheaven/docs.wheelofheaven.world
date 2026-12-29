+++
title = "Roadmap"
description = "What the Wheel of Heaven Translation Program is translating, in what order, and why. Current production state (2026-11), the 2026-11 library round and the next queue."
weight = 80
+++

This page is the public version of the project's translation
prioritisation. It reconciles three pressures:

- **Strategic value** — exposure, public interest, philological
  legitimacy.
- **Production state** — what is signed off, what is in flight,
  what is queued.
- **Reviewer bandwidth** — the project's single human reviewer
  bottleneck.

The prioritisation favours **finishing what is started** over
starting new work, and **completing a lens-relevant cluster** over
breadth for its own sake.

This is the *roadmap* — the ordering and the next picks. The
*acquisition strategy* that determines what enters the queue at all
(traditions, source-licence posture, Edition vs Translation track)
lives at
[Library Acquisition Program](@/contributing/content/library-acquisition.md).

## Production state (2026-11)

**58 Wheel of Heaven Translation books carry published text** in `catalog.json` (status `partial` or `complete`).
A further 62 Translation-track books are registered as `planned`.
Nearly every drafted chapter is signed off as `stable`.
Three books are still at `reviewer-approved`: Atrahasis, the Hidden Words and the Oomoto Shin'yu.
1 Enoch and Jubilees 1–12 were transcribed and translated again from manuscripts in 2026-12 (see [Lessons](#lessons-from-2026-08-to-2026-11)).

| Tradition | Books | Scope |
|---|---|---|
| Hebrew Bible | 24 | Genesis (50 ch) and Daniel (12 ch) in full; Isaiah 1–45 in full plus 48, 53, 54 and 65 (49 ch, 1,008 verses); every chapter the Raëlian canon cites in Exodus, Leviticus, Numbers, Deuteronomy, Joshua, Judges, 1–2 Samuel, 1–2 Kings, Job, Psalms, Proverbs, Ecclesiastes, Jeremiah, Ezekiel, Amos, Jonah, Micah, Zephaniah and Zechariah |
| New Testament and early Christian | 7 | Matthew, Mark, Luke, Acts, 1 Thessalonians and Revelation (canon-cited chapters); Gospel of Thomas, all 114 logia (Coptic) |
| Apocrypha and Pseudepigrapha | 4 | 1 Enoch (47 ch), Jubilees 1–12, Wisdom of Solomon (cited chapters), Tobit 12 |
| Qur'an | 1 | 2:30–39, 11:25–49, 15:26–44 and the canon-engaged 21:1–5, 54:1, 56:15–24 (70 ayahs, version 2.0.0, re-based on the manuscripts) |
| Mesopotamian | 9 | Gilgamesh XI, Adapa, Atrahasis I–III, Eridu Genesis (= flood-story-woh, translated anew from the Nippur tablet, 2026-12); under revision, to be translated again: Atrahasis III, Enki and Ninmah, Enki and Ninhursag, Song of the Hoe, Sumerian King List; Enūma eliš IV:93–146, V:1–26, VI:1–44 (124 lines from the oldest public-domain tablets, 2026-12) |
| Ugaritic | 1 | Baal Cycle KTU 1.1–1.4 (under revision, no open licence) |
| Hekhalot | 1 | Shi'ur Qomah ch. 1 |
| Greek (classical) | 1 | Hesiod's Theogony, complete (1022 lines + the 929a–t variant passage) |
| Persian / Zoroastrian | 1 | Vidēvdād Fargard 2 (Avestan) |
| Bahá'í | 2 | Hidden Words (Arabic + Persian parts); Tablet of the Universe, cosmology section (Arabic) |
| Caodai | 1 | Thánh Ngôn Hiệp Tuyển vol. 1, ten messages (version 1.1.0, re-based on the 1928 print) |
| Oomoto | 1 | Oomoto Shin'yu (first fude) |
| Manichaean | 1 | Chinese Hymnscroll, first hymn (70 couplets) |
| Tenrikyō | 1 | Ofudesaki Part 6 (134 verses) |
| Jain | 1 | Kalpa Sūtra, the homage and sūtras 1–30 (31 units) |
| Shintō | 1 | Kojiki, Chamberlain sections I–II (17 clauses) |
| Cheondogyo | 1 | Donggyeong Daejeon: Podeok-mun (30 verses) |
| Korean myth | 1 | Samguk yusa: Iryeon's preface and the Old Joseon (Dangun) entry (27 verses) |
| Buddhist | 1 | Aggañña Sutta (Dīgha Nikāya 27), the whole sutta (34 units, 2026-12) |
| Vedic | 2 | Rig Veda 1.164, 10.90, 10.121, 10.129 (85 ṛcs); Śatapatha Brāhmaṇa 1.8.1.1–11, Manu and the Flood (11 kaṇḍikās), both from the first printings (2026-12) |

A ninth text from the 2026-11 round, the Caodai **Pháp Chánh Truyền**, is translated and signed off but not published.
It is held until 2028-01-01 (see [The 2026-11 library round](#the-2026-11-library-round)).

**Production glossary.**
The central glossary is at version 6.0.0 with 817 terms.
It covers eight source languages: Hebrew, Sumerian, Akkadian, Ugaritic, Arabic, Greek, Avestan and Coptic.
Distribution: 734 `direct` / 75 `inferred` / 8 `speculative`.
The `speculative` share stays under one percent of entries, which is a deliberate discipline.

**Per-translation overlay glossaries.**
Every Translation-track book now has its own overlay.
The books in the newer pipeline languages (Classical Chinese, Japanese, Prakrit, Vietnamese and the Bahá'í Arabic) keep their lexical decisions in their overlays and add nothing to the central glossary.
The mechanism is described in
[Glossary system](@/contributing/content/source-text-translation/glossary-system.md).

**Multi-language fanout.** Operational; runs after a book reaches
`stable`. See [Translations](@/contributing/content/translations.md).

## Shipped since 2026-08

The active model is **named pick + verified queue**, not numbered phases.
Both 2026-08 top picks shipped, and the canon-cited Bible program closed.

- **Vidēvdād Fargard 2** — the first Avestan text; signed off 2026-10-31.
- **Gospel of Thomas** — the first Coptic text; all 114 logia in three blocks, signed off 2026-10-31 to 2026-11-01.
- **Canon-cited Bible program** — every biblical chapter cited in *The Book Which Tells the Truth*, *Extraterrestrials Took Me to Their Planet* and *Let's Welcome the Extraterrestrials* is translated: 98 chapters, completed 2026-11-02.
  It opened nineteen new Translation-track books, from Leviticus and Numbers to Tobit and 1 Thessalonians.
  Revelation 5 is among them, so the gap in the Revelation throne-vision sequence is closed.
- **Isaiah 1–45 in full** — six waves signed off 2026-11-26 and 2026-11-27, on top of the cited chapters 48, 53, 54 and 65.
  Chapters 46–47, 49–52, 55–64 and 66 remain.
- **Genesis reading lenses** — Genesis 1–9 gained the Reading and Meaning lenses (2026-11-27 to 2026-11-29).
  See [Genesis lenses](@/contributing/content/genesis-lenses.md).

## The 2026-11 library round

The round was founder-approved on 2026-11-29.
Every text went through Translator → Editor → independent Reviewer → founder sign-off.
Every source is a public-domain print, transcribed by hand from page images.
Every new source was independently second-read; for the re-based Thánh Ngôn Hiệp Tuyển the direct second read is still open.

**Six new traditions.**

| Tradition | Text | Source print | Language |
|---|---|---|---|
| Manichaean | Chinese Hymnscroll (摩尼教下部讚), first hymn, 70 couplets | Taishō vol. 54 no. 2140 (Tokyo 1928) | Classical Chinese |
| Tenrikyō | Ofudesaki Part 6, 134 verses | 1929 typeset edition (National Diet Library) | Japanese |
| Jain | Kalpa Sūtra, homage and sūtras 1–30 | Jacobi, Leipzig 1879 | Ardhamāgadhī Prakrit |
| Shintō | Kojiki, sections I–II, 17 clauses | Kokushi taikei vol. 7 (1898, National Diet Library) | Old Japanese (kanbun) |
| Cheondogyo | Donggyeong Daejeon: Podeok-mun, 30 verses | 1883 Gyeongju woodblock (facsimile, National Assembly Library) | Classical Chinese |
| Korean myth | Samguk yusa: preface and Old Joseon (Dangun), 27 verses | 1512 Gyeongju woodblock, Kyujanggak copy | Classical Chinese |

The Manichaean pilot was first planned on the Coptic Psalm-book.
That source is blocked (see [What does not enter the queue](#what-does-not-enter-the-queue-and-why)), so the pilot moved to the Chinese Hymnscroll.
The Kojiki was first planned inside the Oomoto tradition.
It now has its own Shintō tradition; the Oomoto book keeps a cross-reference.

**Build-outs in existing traditions.**

- **Bahá'í: Tablet of the Universe** (Lawḥ-i-Aflákiyyih), the cosmology section, 49 verses.
  The copy text is the Cairo 1910 printing (*Makátíb-i 'Abdu'l-Bahá*, vol. 1).
  It is collated with the Tehran 1908 Mílání lithograph.
- **Caodai: Thánh Ngôn Hiệp Tuyển, re-based.**
  The first chapter was translated in 2026-07 from the daotam.info e-text.
  That e-text follows a later edition.
  The chapter is now re-based on the 1928 Tây Ninh print (BnF 8-INDOCH-808, on Gallica): 102 verses changed in the source, 26 in the English.
  The revision is version 1.1.0.
- **Caodai: Pháp Chánh Truyền**, 47 units, translated from the 1932 second printing and signed off.
  The 1928 first printing has a different wording, so the 1932 text is the one translated.
  A text first published in 1932 is still under US copyright until the end of 2027.
  The book is therefore held out of the public repositories and publishes from **2028-01-01**.
  Its catalog entry stays `planned` with `publishNotBefore: "2028-01-01"`.

**Two new pipeline languages.**
The round added `lzh` (Classical Chinese) and `pka` (Ardhamāgadhī Prakrit) to `catalog.json.languageCodes`.
The Kojiki source is Old Japanese in hybrid kanbun; it is stored under `ja`.

**Open checks recorded at sign-off.**
These are open items, not blockers: the Hymnscroll manuscript S.2659 and Tsui Chi 1943; the Kalpa Sūtra commentaries (Subodhikā, Lalitavistarā); the original 1883 impression of the Donggyeong Daejeon (the scan is a facsimile); INBA 55 as a third witness for the Tablet; a direct Gallica second read of the Thánh Ngôn Hiệp Tuyển.

## Lessons from 2026-08 to 2026-11

- **Online e-texts are not copy sources.**
  The daotam.info e-texts follow later editions of the Caodai books.
  The 1928 print differs from them in 102 of 111 verses of the first chapter.
  They stay useful as cross-checks.
  The same rule now covers CBETA, Wikisource, the Bahá'í Reference Library e-texts and similar portals.
- **A source layer must be a real edition.**
  A check on 2026-11-26 found that the Ge'ez of 1 Enoch and Jubilees did not reproduce the printed editions.
  Jubilees 1–12 was transcribed and translated again from a 15th-century manuscript in 2026-12.
  1 Enoch 1–36 and 72–82 followed, from the Greek Codex Panopolitanus and the Ge'ez manuscript Gunda Gunde 151.
  Both stay Provisional until a specialist has checked them.
- **The working rule since the 2026-11 round:** every source is a public-domain print, transcribed by hand from page images and second-read by a separate pass.
  The second read is recorded in each source file's `verificationStatus`.

## Next queue (2026-11)

The 2026-11 coverage audit ranked the traditions the site discusses against what the Library holds.
Its ranked list is the queue for the next rounds.
Licences for these candidates are not yet verified; each goes through source acquisition first.

| # | Tradition | Text (scope) | Language | Why |
|---|---|---|---|---|
| 1 | Buddhism | Aggañña Sutta (DN 27), with DN 16 selections | Pāli | The only canonical-tier tradition with no text in the Library; DN 27 is an origins narrative of beings descending from the Ābhassara realm |
| 2 | Islam | Qur'an extension: 11:25–49 (Nūḥ), 2:30–39 (Adam), 15:26–44 (Iblīs) | Arabic | Canonical tier; the datasets already point to Sura 11 |
| 3 | Kabbalah | Zohar: Idra Rabba and the Bereshit opening | Aramaic | The canon names the Kabbalah; the Idra continues the Shi'ur Qomah line |
| 4 | Vedic | Śatapatha Brāhmaṇa 1.8.1 (Manu and the fish) with RV 1.164, 10.90, 10.121, 10.129 | Vedic Sanskrit | Closes the Indic flood row; first Sanskrit source layer |
| 5 | Mesopotamian | Enūma Eliš, Tablets I–VII | Akkadian | Four myth-index rows; the Edition stub lacks Tablet III |
| 6 | Egyptian | Book of the Heavenly Cow | Middle Egyptian | The Egyptian destruction-and-withdrawal narrative |
| 7 | Greek | Homer selections (*Odyssey* 4, 11; *Iliad* 4, 20) | Homeric Greek | The most-cited untranslated text on the site |
| 8 | Maya | Popol Vuh selections | K'iche' | Named in the canon; three attempts at making humans |
| 9 | Norse | Völuspá; Gylfaginning 5–8 | Old Norse | Five myth-index rows; needs a new tradition id |
| 10 | Zoroastrian | Bundahishn ch. 1 and the 12,000-year chapter (Indian recension) | Pahlavi | The Iranian world-ages chronology |

Runners-up from the same audit: Baal Cycle KTU 1.5–1.6, Kalevala runes 10 and 39–43, Pirkei de-Rabbi Eliezer 3–24, Ovid *Metamorphoses* 1, the Kumulipo, Molina 1575, and Nihon Shoki 1–2 after the Kojiki.

### Cluster completion within shipped traditions

Closing existing clusters still comes before breadth.

- **Hebrew Bible:** Isaiah 46–47, 49–52, 55–64 and 66; Job 39 (closes the `{1–2, 38–42}` scope).
- **Pseudepigrapha:** more chapters of Jubilees; Enoch Parables 37–71 (deferred, Ge'ez competence risk).
- **Mesopotamian:** Etana, Enmerkar and Aratta, Enūma Eliš, Descent of Inanna / Descent of Ishtar, Anzu, Erra and Ishum, Instructions of Shuruppak.
- **Levantine/Ugaritic:** Baal Cycle KTU 1.5–1.6, Aqhat, Rephaim texts, Kirta, Shachar and Shalim.
- **Shintō:** Kojiki sections III–VI (Onogoro, the union, the birth of the islands and of the many kami).
- **Tenrikyō, Jain, Manichaean:** further Ofudesaki parts; the Kalpa Sūtra from sūtra 31 (Triśalā's dreams); the rest of the Hymnscroll.
- **Korean:** Samil sin'go and Yongdam Yusa are recorded as later candidates.
- **Caodai:** the election and Nữ Phái clauses of the Pháp Chánh Truyền as a later chapter, under the same 2028 embargo; Kinh Thiên Đạo và Thế Đạo; Tân Luật.

The 2026-06 pilot wave is mostly done.
Its remaining pilots are the Song of Emergence (CTH 344, Hittite) and the Book of the Heavenly Cow (Egyptian).
The selection logic and the per-tradition acquisition tables are at the
[Library Acquisition Program](@/contributing/content/library-acquisition.md).

## Resource reality and what would change the plan

The phase ordering assumes a single named human reviewer (currently
Zara Zinsfuss) with finite throughput. **If reviewer bandwidth
expands** — adding a named second human reviewer with source-language
competence — multiple pilots can run in parallel and the queue
loosens substantially.

**If a credentialed scholar of a specific tradition joins the
project**, that tradition can move earlier in the queue. A named
Bahá'í scholar with Persian competence could front-load Kitáb-i-Íqán;
a named Akkadianist could parallelise Atrahasis and Enuma Elish.

**If a multi-model drafting pipeline becomes operational** (Claude +
GPT in parallel, with the Editor receiving both drafts), the
Translator stage gains a quality multiplier without reviewer
bandwidth growth. This is the most likely near-term expansion.

## What does not enter the queue (and why)

Some texts on the corpus's reference shelf are deliberately
*excluded*, not merely deferred. Recording the exclusion is part of
the project's discipline.

| Text / corpus | Why excluded |
|---|---|
| ***Chronicle of Akakor*** | Provenance contested enough that giving it the same treatment as Genesis would damage the credibility of the library. |
| **Scientology corpus** | Aggressively enforced copyright; no ancient source-language layer; no canonical overlap with the Raëlian lens. |
| **Heaven's Gate material** | No scriptural corpus of scholarly standing; association is actively harmful to the project's credibility discipline. |
| **Urantia Book, Oahspe** | PD-US but no original-language scholarship is possible (modern channeled English); association risk outweighs breadth gain. Editorial call recorded; revisit only by explicit human decision. |
| **Kolbrin, Book of Dzyan** | Modern fabrications without manuscript provenance. |
| **Mahābhārata program / vimāna literature** | The popular English-language readings (vimanas, *Mausala Parva* nuclear weapons) are exactly the kind of low-credibility ancient-astronaut material the project's editorial standards are designed to resist. Only targeted Rig Veda and Śatapatha Brāhmaṇa selections are in scope. |
| **Dead Sea Scrolls editions** (Genesis Apocryphon, Book of Giants) | Every edition is copyrighted; the Leon Levy DSS images are gratis but not openly licensed. Revisit only if open transcriptions appear. |
| **Coptic Manichaean Psalm-book** (Allberry 1938) | Allberry's 1938 edition is the oldest print. Its US copyright was restored under the URAA and runs to the end of 2033, and the available scans are lending-only. The Manichaean pilot uses the Chinese Hymnscroll instead. Revisit from 2034. |
| **Daesoon Jeongyeong** (Daesoon Jinrihoe) | Not public domain in Korea until 2038. Revisit then. |

Earlier roadmaps treated **Book of Mormon material, Kojiki, and
Egyptian Pyramid Texts** as deferred. That position was reversed in
2026-06 — the LDS Restoration Scriptures are now shipped under the
Edition track; the Kojiki entered the queue in the Oomoto context
(where its kami names are load-bearing) and shipped in 2026-11 under its
own Shintō tradition; Egyptian work begins with
the Heavenly Cow and the Pyramid Texts ascent spells.

## Cross-references

- The catalogue of texts the Raëlian canon engages — the source pool
  the roadmap selects from — is at the *Reference corpus of the
  Raëlian canon* wiki entry on the main site.
- The current production glossary state lives at
  `data-content/i18n/translation-glossary.json` in the data-content
  repository.
- The pilot-wave source acquisitions live at
  `data-library/{slug}-woh/source-{lang}-1.json` in the data-library
  repository — immutable provenance per file.
- The selection logic and exhaustive per-tradition acquisition tables
  are at
  [Library Acquisition Program](@/contributing/content/library-acquisition.md).
