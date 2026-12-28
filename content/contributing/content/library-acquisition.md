+++
title = "Library Acquisition Program"
description = "How Wheel of Heaven decides which religious and mythological texts enter the Library: the original-language-first rule, Edition vs Translation tracks, the 28 traditions, and what a planned book looks like on disk."
weight = 45
+++

The Wheel of Heaven Library is being built to be authoritative on two
axes at once: **breadth** like the Internet Sacred Text Archive and
**scholarly depth** like Sefaria. This page documents the acquisition
program that decides which texts enter the corpus, in which form, and
in what order.

The companion pages:

- [Source-Text Translation](@/contributing/content/source-text-translation/_index.md)
  is the *production* side — how a chapter becomes a WoH Translation
  once it has been acquired.
- The
  [Translation Roadmap](@/contributing/content/source-text-translation/roadmap.md)
  is the *prioritisation* side — what's next in the queue.
- This page is the *strategic frame* — what's in the corpus and why.

## The strategic frame

Two principles, both load-bearing:

**Original language first.** The library acquires texts in their
**source language**, not as existing translations. Where no usable
public-domain English exists, the project translates the source
text in-house through the
[WoH Translation pipeline](@/contributing/content/source-text-translation/workflow.md).
This is the legal moat (a CC0 corpus cannot rest on copyrighted
critical editions) and the scholarly moat (for many texts, the WoH
translation will be the only freely-licensed modern English version
on the web).

**Read through the Raëlian-canon lens, presented at scholarly
register.** Comparative material is read with the Raëlian canon as
foundational. Other traditions, scientific context, and critical
scholarship are included, but they sit in dialogue with the canon,
not as alternatives competing for canonical status. The lens lives
in the apparatus — glossary entries, per-verse commentary — not in
the translated text itself. The discipline is recorded throughout
[Principles](@/contributing/content/source-text-translation/principles.md).

## Two tracks

| Track | What ships | When to use |
|---|---|---|
| **Edition track** | A public-domain edition hosted directly (ASV Bible, 1830 Book of Mormon, 1921 Pearl of Great Price, Tanzil Arabic Qur'an, Charles 1917 1 Enoch) | The text's original language is English, or a serviceable PD edition exists and translation effort is better spent elsewhere |
| **Translation track** (`-woh`) | `source-{lang}-{N}.json` (immutable PD or openly-licensed source) + fresh English translation + glossary + per-verse commentary via the three-agent pipeline | The WoH-lens leverage lives in lexical choices, or no usable PD English exists (the moat case) |

Every tradition entering the program starts with **an Edition-track
or small Translation-track pilot first**; full build-out is gated on
the pilot proving the pipeline handles the new language. The
two-track distinction is also reflected at the book level — the
`translationProgram: true` flag in `catalog.json` marks Translation
track books, conventionally suffixed `-woh` in their slug.

## Source-licence classes

A recurring clean pattern: the **digital portal** is unlicensed or
non-commercial, but the **print edition it was keyed from** is fully
public domain. When in doubt, key from the PD print scan and treat
the portal as a collation aid.

| Class | Examples | Posture |
|---|---|---|
| **PD** | Westminster Leningrad Codex (via Sefaria), Tregelles GNT, avesta.org / Geldner 1886–96, Naville 1886 (BoD), Sethe 1908–22 (Pyramid Texts), pre-1930 LDS editions | Ship freely; preferred |
| **CC BY-SA / CC BY** | ORACC, Thesaurus Linguae Aegyptiae (HuggingFace dumps), Perseus canonical-greekLit, First1KGreek, Coptic Scriptorium | Shippable with attribution; the BY-SA transliteration layer is labelled distinctly from the CC0 project text |
| **CC BY-NC / BY-NC-SA / BY-NC-ND** | eBL (electronic Babylonian Library; CC BY-NC-SA 4.0), SEAL (CC BY-NC-ND), ETCSL (© its authors; archived corpus CC BY-NC-SA 3.0), Copenhagen Ugaritic Corpus (CC BY-NC) | Collation aid and line numbering only: their readings are not copied into a CC0 book. Where a book was nevertheless built on one, it records the upstream term in its `licensing` block. See [Library Book Format](@/reference/library-book-format.md) for the licensing inheritance pattern |
| **FREE (no licence)** | hethport.net Hittite editions, daotam.info (Caodai), reikaimonogatari.net (Oomoto), Bahá'í Reference Library | Usable as working base; ask permission before shipping the source layer; the PD print or lithograph behind it is the clean fallback |
| **NC e-text over a PD print** | CBETA (Taishō), Bahá'í Reference Library documents, daotam.info, Wikisource transcriptions under CC BY-SA | Collation only. Since the 2026-11 round the copy source is the PD print itself, transcribed by hand from page images (NDL, Gallica, archive.org, Wikimedia Commons, H-Bahai) and second-read. The daotam.info e-texts follow later editions than the 1928 print |
| **BLOCKED** | DJD / Dead Sea Scrolls editions, CTH 789 Song of Release, machine-readable Greater Bundahishn, Coptic Manichaean Psalm-book (Allberry 1938; US to 2033), Daesoon Jeongyeong (Korea, PD from 2038) | Deferred; tracked but not queued |
| **Embargoed (translated, held)** | Pháp Chánh Truyền, 1932 printing (US copyright to the end of 2027) | Translated and signed off; kept out of the public repositories until `publishNotBefore` (2028-01-01) |

The `baal-cycle-woh` book's "best-effort reconstruction" provenance
model is the established precedent for cases where even the working
base is mixed: the source file's `source.versionTitle` declares
"reconstruction from named scholarly editions", and every reference
edition consulted is cited verbatim in `source.citation`.

## The 28 traditions

`data-library/catalog.json` defines twenty-eight traditions, each with
zero or more collections. The boundaries are deliberately broad
(e.g. "Levantine" covers the Ugaritic corpus and West-Semitic
material in Hittite preservation) and the IDs are stable. New
collections are added under an existing tradition before a new
tradition is added.
The 2026-11 library round added six: `manichaean`, `tenrikyo`, `jain`, `shinto`, `cheondogyo` and `korean`.
The Buddhist pilot (2026-12) added `buddhist`.
The category pass of 2026-12-23 added `gnostic` (six books moved from `christian`).

Each tradition has a `group`, one of the five entries in `catalog.json.groups`: `raelian`, `bible-and-quran`, `ancient-near-east-mediterranean`, `india-east-asia`, `modern-revelations`.
The groups order the overview, the filter menu and the list of books on `/library/`; they do not appear in URLs.
A tradition without a published book (`judaic`, `ancient-astronaut`) stays in the catalog and is not shown to readers.
A new tradition needs a `group`, and an icon bound to its ID in `data/icons.json` ([section-icons](@/components/macros/section-icons.md)).

The catalog lists **225 books**.
172 carry text (116 `complete`, 56 `partial`) and 53 are `planned`.
124 of them are Translation-track books: 77 with text, 47 planned.
The counts below are from `catalog.json` as of 2026-12-23.
"With text" means status `partial` or `complete`; many Translation-track books are selections by design, and a selection is always `partial`.

| Tradition ID | Name | With text / planned | Representative books |
|---|---|---|---|
| `raelian` | Raëlian Corpus | 3 / 1 | The Book Which Tells the Truth, Extraterrestrials Took Me to Their Planet, Let's Welcome the Extraterrestrials; Sensual Meditation planned |
| `hebrew-bible` | Hebrew Bible | 60 / 0 | Tanakh Edition (36 books); 24 WoH books: Genesis and Daniel in full, Isaiah 1–45 plus the cited chapters, and every canon-cited chapter of 21 more books |
| `christian` | Christian Texts | 33 / 0 | New Testament Edition (27 books); 6 WoH books: Matthew, Mark, Luke, Acts, 1 Thessalonians, Revelation (cited chapters) |
| `gnostic` | Gnostic and Nag Hammadi Texts | 1 / 5 | Gospel of Thomas (all 114 logia); Pistis Sophia, Apocryphon of John, Hypostasis of the Archons, On the Origin of the World, Hymn of the Pearl planned |
| `judaic` | Judaic Texts | 0 / 0 | Genesis Apocryphon, Book of Giants (both BLOCKED) |
| `ancient-astronaut` | Ancient Astronaut Corpus | 0 / 0 | Reference shelf |
| `apocrypha` | Apocrypha & Pseudepigrapha | 6 / 7 | Charles's 1 Enoch and Jubilees (Edition); WoH 1 Enoch, Jubilees 1–12, Wisdom of Solomon, Tobit; 2 Enoch, Ascension of Isaiah, Apocalypse of Abraham, Life of Adam and Eve, Sibylline Oracles, Testament of Solomon, 4 Ezra planned |
| `islamic` | Islamic Texts | 2 / 0 | Qur'an (Edition + WoH selections) |
| `mesopotamian` | Mesopotamian Texts | 13 / 8 | Ten WoH books (Gilgamesh XI, Adapa, Eridu Genesis, Enki and Ninmah, Enki and Ninhursag, Song of the Hoe, Atrahasis, Sumerian King List, Enūma eliš pilot IV:93–146, V:1–26, VI:1–44 from the oldest tablets; Etana); Enmerkar, the two Descents, Anzu, Erra, Shuruppak planned |
| `mormon` | Latter-day Saint Texts | 19 / 0 | Book of Mormon (1830 Edition), Pearl of Great Price (Book of Abraham, Moses, JS—History), D&C selections |
| `western_esoteric` | Western Esoteric Texts | 1 / 1 | Corpus Hermeticum; Poimandres planned |
| `egyptian` | Egyptian Texts | 3 / 2 | Papyrus of Ani; Book of the Heavenly Cow; Memphite Theology; Pyramid Texts, Book of the Dead planned |
| `vedic` | Vedic Texts | 3 / 1 | Rig Veda Book X; Rig Veda, four hymns (Müller 1854, Aufrecht 1863); Śatapatha Brāhmaṇa 1.8.1, Manu and the Flood (Weber 1855); Bhagavad Gītā planned |
| `levantine` | Levantine Texts | 1 / 4 | Baal Cycle (KTU 1.1–1.4); Aqhat, Rephaim, Kirta, Shachar and Shalim planned |
| `kabbalah` | Kabbalah & Jewish Mysticism | 2 / 2 | Shi'ur Qomah; Zohar (Idra selection); 3 Enoch, Sefer Yetzirah planned |
| `bahai` | Bahá'í Writings | 2 / 5 | Hidden Words; Tablet of the Universe (cosmology section, 2026-11); Kitáb-i-Íqán, Some Answered Questions, Seven Valleys, Aqdas, Gems planned |
| `caodai` | Caodaist Canon | 1 / 3 | Thánh Ngôn Hiệp Tuyển vol. 1 (re-based on the 1928 print, 2026-11); Pháp Chánh Truyền translated, held to 2028-01-01; Kinh Thiên Đạo và Thế Đạo, Tân Luật planned |
| `oomoto` | Oomoto Scriptures | 1 / 2 | Oomoto Shin'yu; Reikai Monogatari, Michi no Shiori planned |
| `anatolian` | Hittite & Hurrian Texts | 9 / 0 | Song of Emergence, Song of Ullikummi, Illuyanka, Telipinu, Song of Hedammu, Song of Silver, Elkunirsha and Ashertu, Appu and His Two Sons, The Sun-god, the Cow and the Fisherman (all from TLHdig, Provisional) |
| `persian` | Persian & Zoroastrian Texts | 1 / 5 | Vidēvdād Fargard 2; Gathas, Zamyad and Tishtar Yashts, Bundahishn, Ardā Wirāz planned |
| `greek` | Greek Texts | 3 / 7 | Theogony (complete); Works and Days; Berossus; Prometheus Bound, Timaeus, Critias, Homeric Hymns, Philo of Byblos, Apollodorus, Diodorus planned |
| `manichaean` | Manichaean Texts | 1 / 0 | Chinese Hymnscroll, first hymn (Classical Chinese, Taishō 1928) |
| `tenrikyo` | Tenrikyō Scriptures | 1 / 0 | Ofudesaki Part 6 (Japanese, 1929 edition) |
| `jain` | Jain Scriptures | 1 / 0 | Kalpa Sūtra, homage and sūtras 1–30 (Ardhamāgadhī Prakrit, Jacobi 1879) |
| `shinto` | Shintō Classics | 1 / 0 | Kojiki, sections I–II (Kokushi taikei 1898); sections III–VI planned within the book |
| `cheondogyo` | Cheondogyo Scriptures | 1 / 0 | Donggyeong Daejeon: Podeok-mun (Classical Chinese, 1883 woodblock) |
| `korean` | Korean Myth and Classics | 1 / 0 | Samguk yusa: preface and the Old Joseon (Dangun) entry (1512 woodblock) |
| `buddhist` | Buddhist Scriptures | 2 / 0 | Aggañña Sutta (Dīgha Nikāya 27), the whole sutta (Pāli, PTS 1911), as Edition and WoH translation |

For the canonical list with full multilingual names and
descriptions, read `catalog.json.traditions` directly.

## The acquisition catalogue

Every text the project intends to acquire is recorded in
`catalog.json` with `status: "planned"` and a populated
`versionSource` field that names the specific open-licensed source
edition the translation will be built from. Two examples, as first
registered (both have since shipped and changed status):

```json
{
  "slug": "vendidad-woh",
  "code": "VID-WOH",
  "tradition": "persian",
  "collection": "woh-translations",
  "originalLang": "ave",
  "primaryLang": "ave",
  "status": "planned",
  "priority": 5,
  "versionSource": "Geldner, Avesta: the Sacred Books of the Parsis, vol. 3 (1886-96, PD); avesta.org as collation aid; Darmesteter SBE 4 (1880, PD) as reference",
  "translationNote": "Planned Wheel of Heaven Translation from the Avestan. Initial scope: Fargard 2 — Ahura Mazda warns Yima of catastrophic winters and commands the vara, an enclosed refuge stocked with the seed of every species; the strongest engineered-survival narrative outside the flood cluster.",
  "wohCurated": true,
  "translationProgram": true
}
```

```json
{
  "slug": "book-of-abraham",
  "code": "ABR",
  "tradition": "mormon",
  "collection": "lds-restoration",
  "originalLang": "en",
  "primaryLang": "en",
  "status": "planned",
  "priority": 5,
  "versionSource": "Pearl of Great Price, pre-1930 PD editions (1851 Liverpool; 1921), via Wikisource/archive.org",
  "translationNote": "Edition track: PD pre-1930 text hosted directly...",
  "versionLicense": "Public Domain"
}
```

`priority` is a coarse integer ordering (5 = pilot wave / cluster
completion, 6 = build-out, 7 = long tail). `status` flips from
`planned → partial → complete` automatically as chapters ship — see
[Library Book](@/contributing/content/library-book.md#catalog-validation).

The exhaustive per-tradition source assessments — which open edition
to key from, which print is PD, which reference translation is
acceptable — are at
[Source acquisition](@/contributing/content/source-text-translation/source-acquisition.md).

## Sensitivity carve-outs

Some living traditions are entered with conservative posture, stated
in the relevant book's methodology note:

- **Qur'an** — divine names (Allāh, ar-Raḥmān, ar-Raḥīm) and the
  Throne (al-`Arsh) held in transliteration with carve-outs;
  consult Muslim scholarship before shipping speculative readings.
- **Bahá'í** — divine titles held in transliteration on first pass;
  WoH translations stated as unofficial and independent of the
  authorised Bahá'í World Centre renderings; transcribe from PD
  lithographs (H-Bahai, INBA facsimiles via Afnan Library) rather
  than copying the BWC e-texts, sidestepping edition-copyright
  claims.
- **LDS** — Edition track only (no source-language layer exists);
  pre-1930 edition explicitly named; the Book of Abraham's relation
  to the Joseph Smith Papyri is an active controversy, hosted in
  wiki/commentary with `critical` sourcing, not in the edition
  itself.
- **Caodai, Oomoto** — small traditions with living hierarchies;
  courtesy contact with the source-text archives
  (daotam.info, reikaimonogatari.net, Oomoto Foundation) accompanies
  any licence-status questions.
  The copy text is the earliest PD print available, not the archive's e-text.
- **Tenrikyō, Cheondogyo** — living traditions; the notes report the
  tradition's own reading in its own terms (for the Ofudesaki, the
  compilers' prewar commentary), and any Wheel of Heaven comparison
  stays in labelled commentary, never in the translated line.

## What this is not

This is an acquisition catalogue, not a delivery schedule. Reviewer
bandwidth remains the binding constraint. The 68 planned books in
`catalog.json` (as of 2026-11-29) represent verified sourcing — every entry has a real
open-licensed source edition identified — but the rate at which they
move from `planned` to `partial` to `complete` is set by the
[roadmap](@/contributing/content/source-text-translation/roadmap.md),
not by their presence in this catalogue.
