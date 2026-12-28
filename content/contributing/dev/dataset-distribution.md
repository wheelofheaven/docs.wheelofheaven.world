+++
title = "Dataset Distribution"
description = "How the CC0 datasets are packaged and mirrored to HuggingFace and Kaggle — the build_distribution.py packager, the upload flow, and how to update a mirror."
template = "page.html"
weight = 37
+++

The Wheel of Heaven [datasets](/reference/datasets/) live primarily on the API
(`/v1/datasets/`, `/v1/graph/`) with human-facing landing pages on www. Because
they are CC0, we also mirror them to high-authority data platforms — for
backlinks, for reach into the ML and data-science communities, and for a second
discovery surface. This page documents that packaging and upload pipeline.

## Why HuggingFace + Kaggle (and not a DOI repository)

We evaluated Zenodo and the other DOI-minting archives first. Zenodo
automatically **de-ranks uploads from unverified individual accounts** — hiding
them from its own search while leaving them visible to duplicate-checkers —
which would defeat the discoverability goal the mirrors exist to serve.
HuggingFace and Kaggle give high-authority backlinks and a real audience without
that risk, and **Kaggle is itself a Google Dataset Search source**, so it
restores the second Dataset-Search listing without a DOI. If academic DOIs
become worthwhile later, **Harvard Dataverse** and **OSF** are the
individual-friendly, Dataset-Search-indexed options (both mint DataCite DOIs,
neither de-ranks individuals).

## The packager

`api.wheelofheaven.world/scripts/build_distribution.py` assembles a
self-contained upload folder per dataset per platform. Stdlib only; no network
and no accounts, so it is fully runnable offline.

```
python scripts/build_distribution.py --kaggle-user <handle>
```

Output lands under `scripts/dist/` (git-ignored):

```
scripts/dist/
├── huggingface/<slug>/   # README.md dataset card + data files
└── kaggle/<slug>/        # dataset-metadata.json + data files
```

The dataset list and metadata (title, subtitle, blurb, keywords, columns, files,
landing URL) live in the `DATASETS` table at the top of the script — add an
entry there to include a new dataset in the mirrors.

- **HuggingFace card** — YAML frontmatter (`license: cc0-1.0`, `pretty_name`,
  `tags`, `language`) plus a markdown body with the record count, column list,
  provenance, and a citation line.
- **Kaggle metadata** — `dataset-metadata.json` with `title`, a 20–80-character
  `subtitle` (Kaggle enforces that range — the packager fails loudly if a
  subtitle falls outside it), `licenses: CC0-1.0`, `keywords`, and one
  `resources` entry per file. The `id` is `<owner>/<slug>`, filled from
  `--kaggle-user`.

## HuggingFace upload

The datasets live under the
[`wheelofheaven`](https://huggingface.co/wheelofheaven) organization. Uploading
uses the `hf` CLI (the modern replacement for the deprecated `huggingface-cli`):

```
pip install -U huggingface_hub
hf auth login                      # paste a WRITE-scope token
for s in content-graph flood-myths divine-council-index theomachy-crossrefs world-ages prophets-and-religions myth-index aarne-1910-tale-types; do
  hf upload wheelofheaven/$s scripts/dist/huggingface/$s --repo-type=dataset
done
```

`hf upload` auto-creates the dataset repo on first push.

**Collections.** The org page is organized by two HF collections —
*Comparative Mythology & Classification* (the 9 comparative/classification
datasets) and *Parallel Scripture Corpora* (the 20 translation books) —
created via `huggingface_hub.create_collection` / `add_collection_item`
(note: collection descriptions max **150 chars**). Add every new dataset to
its collection as part of the publish checklist.

**Dataset-viewer gotcha.** With both a `.csv` and a `.json` in the repo the
viewer may pick the JSON builder — and the API's JSON files are single
objects (a `columns` + `rows` envelope) that pyarrow cannot parse, which
kills the viewer (`is-valid` all false, `SplitsNotFoundError`). The packager
therefore emits a `configs:` block in every card pinning the viewer to the
CSV (`data_files: <slug>.csv`); content-graph, which has no tabular file, is
the exception. Diagnose with
`https://datasets-server.huggingface.co/is-valid?dataset=wheelofheaven/<slug>`
and `/splits?dataset=…`. Verify via the public
API: `https://huggingface.co/api/datasets?author=wheelofheaven`.

**Namespace note.** HuggingFace users and organizations share one namespace, so
standing up the `wheelofheaven` org required renaming the personal account to
`zarazinsfuss` first — a one-time, self-serve username change — to free the
`wheelofheaven` handle. Do not delete an account to free a handle: a deleted
namespace returns to the public pool immediately and can be re-registered by
anyone.

## Kaggle upload

The datasets are live under the personal account
[`zarazinsfuss`](https://www.kaggle.com/zarazinsfuss). Kaggle users and
organizations do **not** share a namespace, so no renaming was needed — but note
Kaggle has **suspended organization creation for regular users**, so there is no
`wheelofheaven` Kaggle org; the personal account is the owner (this is the Kaggle
norm and costs nothing in discoverability). Set `--kaggle-user zarazinsfuss` when
packaging, then:

```
pip install kaggle           # needs a phone-verified account + API credential (see below)
for s in content-graph flood-myths divine-council-index theomachy-crossrefs world-ages prophets-and-religions myth-index aarne-1910-tale-types; do
  kaggle datasets create -p scripts/dist/kaggle/$s --public
done
```

Three gotchas:

- **`--public` is required.** `kaggle datasets create` defaults to *private*.
- **Credential.** The CLI authenticates from `~/.kaggle/kaggle.json` (classic
  username+key) *or* the newer `~/.kaggle/access_token` — the Kaggle CLI (≥2.2)
  reads either. A phone-verified account is required to publish.
- **Tags.** Kaggle uses a **controlled tag vocabulary**; free-text keywords in
  `dataset-metadata.json` are rejected on upload ("not valid tags") — the
  dataset is still created, minus the invalid tags. Verified-valid slugs for
  this corpus: **`text`** and **`history`** (for the comparative datasets;
  the translation books use `nlp, translation, text`). `culture`, `religion`,
  `literature`, `digital-humanities` are all invalid. The comparative datasets
  are published with `text, history` (usability ~0.59).

## Flood concordance packages

Before packaging version 1.2, run `python3 scripts/build_flood_concordance.py --check`
in the API checkout. The flood package includes the account CSV, complete
JSON, observation CSV and chronology CSV. Its Hugging Face card declares
separate `default`, `observations` and `chronology` configurations and carries
the source-access and uncertainty limits. Both platform packages state the
dataset's own version rather than the generic distribution date.

`--only flood-myths` replaces only that dataset's generated upload folders;
it preserves other prepared packages. The same applies to `--only myth-index`.
Packaging remains local. Uploading a new version is a separate release action.

## Updating a mirror

When a source dataset changes (a regenerated graph, an edited CSV):

1. Rebuild the packages: `python scripts/build_distribution.py --kaggle-user <handle>`
2. **HuggingFace** — re-run `hf upload …` for the changed slug; it commits a new
   revision to the existing repo.
3. **Kaggle** — `kaggle datasets version -p scripts/dist/kaggle/<slug> -m "notes"`
   (use `version`, not `create`, once the dataset exists).

## Knowledge graph

The `/graph/` knowledge graph is mirrored as
[`wheelofheaven/knowledge-graph`](https://huggingface.co/datasets/wheelofheaven/knowledge-graph)
and Kaggle `zarazinsfuss/wheel-of-heaven-knowledge-graph` (`graph.json`,
`nodes.jsonl`, `links.jsonl`, `topics.json`). Refresh it after the graph is
rebuilt, from the www repo root:

```
mise run graph                                  # static/graph/graph.json, data/graph/topics*.json
python3 scripts/package_graph_dataset.py        # dist/knowledge-graph/{hf,kaggle}/ (untracked)
hf upload wheelofheaven/knowledge-graph dist/knowledge-graph/hf . --repo-type=dataset
kaggle datasets version -p dist/knowledge-graph/kaggle -m "notes"
```

The packager writes the node and link counts into both cards, so the cards
never quote stale figures.

## Keeping the mirrors in sync

**A library book is not published until its dataset is** (strategy Decision 16,
2026-12-14). Hugging Face is the primary home for the datasets, Kaggle a mirror,
and the repositories and the API stay the source of truth. On the day a book
goes live, or a published book changes:

1. Rebuild and upload the book's dataset to Hugging Face, and version it on
   Kaggle (or create it, then read the licence back).
2. Rebuild and upload the parallel corpus, and update the counts and version on
   `/datasets/woh-parallel-corpus/`.
3. For a new book, add it to the collection and set `hf_dataset`,
   `kaggle_dataset` and `dataset_license` on its `/library/` page.
4. If the site's graph changed, rebuild and upload the knowledge graph (see
   above).
5. Run the **Mirror check** workflow in `data-library` (Actions → Mirror check →
   Run workflow); it should report no drift.

The same workflow runs every Monday. It builds every dataset family from `main`
(the translation books and corpus in `data-library`, the comparative datasets in
the API, the knowledge graph from the site's committed graph files) and compares
each file with Hugging Face through `scripts/check_mirrors.py`. A red run lists
the drifted datasets in its summary, and any Hugging Face dataset no packager
builds. It checks Hugging Face only; Kaggle needs a login, so version Kaggle
whenever you upload a changed dataset. It does not rebuild the site graph
itself: run `mise run graph` in www after content changes.

Books on hold for rights reasons stay off both platforms: the two Raëlian
Messages books, and the books in the packager's `HELD` set.

Mirrors drift whenever a book, a dataset or the graph changes after its last
upload. To check by hand, rebuild the packages from a worktree at `origin/main` and
compare each file with the live copy: the Hugging Face tree API
(`/api/datasets/wheelofheaven/<slug>/tree/main`) gives every file's git blob
SHA-1, or the SHA-256 for LFS files, so no download is needed. A difference in
the card or in an empty new column is cosmetic; compare the rows themselves
before deciding a book needs a new Kaggle version (Kaggle versions every upload,
Hugging Face skips unchanged files).

A new book needs three things besides its upload: an entry in the
[Parallel Scripture Corpora](https://huggingface.co/collections/wheelofheaven/parallel-scripture-corpora-6a81add7898aaad44605dcc2)
collection (the flagship `woh-parallel-corpus` stays first), `hf_dataset` and
`kaggle_dataset` on its `/library/` page, and new counts on the
`/datasets/woh-parallel-corpus/` page. New public Kaggle datasets come out with
licence "unknown" in some CLI versions; read the licence back after
`datasets create`.

## Translation datasets

The books of the Wheel of Heaven Translation Program whose translation layer is CC0 (`data-library/*-woh`)
are published as HuggingFace datasets by a **separate** packager,
`data-library/scripts/build_translation_datasets.py` (stdlib only, run from the
data-library repo root). Per book it emits a verse-aligned parallel corpus:

- **`<slug>.jsonl`** — one row per verse: `ref`, `chapter`, `verse`, `original`
  (source script), `original_license`, `original_lang`, `original_attestation`
  (`complete-witness` / `fragment-with-reconstruction` / `reconstruction` /
  `composite-reconstruction`), `transliteration`, `cuneiform` +
  `cuneiform_confidence` (back-rendered, cuneiform books only), `english` (WoH
  translation), `reference_english` (an aligned public-domain reference
  translation — empty where none exists), `reference_version`,
  `reference_license`, `commentary`, `glossary_refs`, `witness_primary`,
  `witness_secondary` — joined from `chapter-*.json` (translation side) and
  `source-*.json` (source apparatus) by `refId`.
- **`glossary.json`** — the per-book translation glossary (`$schema` stripped;
  the term container is `terms` or `entries` depending on the book).
- **`README.md`** — the dataset card (methodology, source provenance, sign-off
  status; internal batch codenames like "Ship A/B" are scrubbed).

**Reference translation.** Each `-woh` book has an aligned public-domain sibling
in `data-library` (e.g. `genesis` beside `genesis-woh`), and `load_reference()`
joins it into `reference_english` on `(chapter, verse)` — so a row shows the
Wheel of Heaven rendering against a neutral control (`elohim` as a plural,
`taninim` as dragons, `ruach` as breath rather than Spirit). 11 of the 20 books
get one: ASV 1901 for the biblical set, the World English Bible for Daniel, and
R. H. Charles's 1917 edition for *Enoch* (whose versification diverges — only
~24% aligns). Jubilees, Shiur Qomah, the Qurʾān, and the non-biblical corpus
(Theogony, the Sumerian poems, the King List) ship reference-less — no aligned
public-domain English edition, or (Isaiah) one whose licence can't be
verified — with an honest card note. The join refuses
any reference whose licence isn't public-domain/CC0, so the corpus stays honestly
**mixed-license**: the Wheel of Heaven layer (translation, commentary, glossary)
is CC0-1.0, the reference column is public domain, and the source column follows
its edition (see below).

**Source-text licences.** `versionLicense` covers the Wheel of Heaven layer, not
the source text. `source_text_license()` reads the licence strings in the source
and chapter files and matches them against `SOURCE_LICENSES`:

| Source | Dataset label | Handling |
|---|---|---|
| SBLGNT (New Testament Greek) | CC BY 4.0 | Greek kept, edition credited on the card, `original_license` filled |
| Perseus and Open Greek and Latin editions (Theogony; Tobit and Wisdom if published) | CC BY-SA 4.0 | Same, with the share-alike term stated |
| Coptic Scriptorium (Gospel of Thomas) | CC BY 4.0 | Coptic kept, Dilley's edition credited |
| ETCSL (Sumerian poems, King List) | none | Not distributed. The five books are under revision (`versionLicense = "LicenseRef-Under-Revision"`), so the packager skips them |

Older versions stay in each platform's history after a re-upload. Add any new
source edition to the table before publishing a book from it, and set the page's
`dataset_license` to match. Kaggle's metadata update rejects its documented id
`CC-BY-4.0`; use its display name, `Attribution 4.0 International (CC BY 4.0)`.

**Selection gates.** `discover_books()` ships a `-woh` book only if it (1) is
**CC0** (`versionLicense == "CC0-1.0"` — refuses anything else), (2) is **not in
`HELD`** (two living-tradition scriptures parked for a rights review, the Hidden
Words and the Oomoto Shin'yu; the Thánh Ngôn Hiệp Tuyển was released on
2026-11-30 once its text rested on the public-domain 1928 print), and (3)
**has translated verses** (the packager skips stubs and source-only books; line-based
poem schemas — `lines[]` instead of `paragraphs[]`, e.g. Theogony — are
supported). The Raëlian canon is © International
Raëlian Movement (not CC0) and excluded by the license gate. Each card gets an
honest **review-status** line (`signed off` / `reviewed per chapter` /
`pending verification` / `draft`) via `review_status()` — never claiming a
sign-off a book lacks. **60 books live** (11,694 aligned verses, 2026-12-02); card
language tags list every original language present in the rows; the subject tag is
`biblical-studies` for books of biblical traditions (catalog `tradition`) and
`religious-studies` otherwise; `verse` is always a
string. Upload the same way:

```
hf upload wheelofheaven/<slug> scripts/dist-hf/<slug> --repo-type=dataset
```

**Kaggle mirror.** `--kaggle-owner <owner>` also emits `dist-kaggle/<slug>/` — the
same `.jsonl` + `glossary.json` plus a Kaggle `dataset-metadata.json` — a second
Google-Dataset-Search surface. The 20 books are live under
[`zarazinsfuss`](https://www.kaggle.com/zarazinsfuss); there is **no
`wheelofheaven` Kaggle org** (Kaggle suspended self-serve org creation for
regular users, so unlike HuggingFace this stays on the personal account):

```
python scripts/build_translation_datasets.py --kaggle-owner zarazinsfuss
kaggle datasets create  -p scripts/dist-kaggle/<slug> --public   # first publish
kaggle datasets version -p scripts/dist-kaggle/<slug> -m "notes" # later updates
```

Two Kaggle gotchas: titles must be 6–50 chars and subtitles 20–80 (the packager
auto-fits both), and Kaggle caps category-tags — passing more than a few *valid*
tags trips "exceeded the max category limit" (which still creates the dataset,
minus tags), so the keyword set is pinned to `nlp`, `translation`, `text`.

**Consolidated corpus.** A full run also writes `woh-parallel-corpus`
([HuggingFace](https://huggingface.co/datasets/wheelofheaven/woh-parallel-corpus),
Kaggle `zarazinsfuss/woh-parallel-corpus`): every book's rows with a `book` column,
one HuggingFace config per book plus a default `all`, a book table on the card, and
CC BY-SA 4.0 as the collection licence (the most restrictive source licence; each
row keeps its own `original_license`). One page gathers the downloads, likes and
citations the per-book datasets would otherwise split.

**Reciprocal links.** The `/library/` index carries a "Download the translations" row
(`library-section.html`, strings `libraryDatasets*` in `config.toml`) that links the
combined corpus page, the Hugging Face and Kaggle organisations and `/datasets/`.
Each `-woh` book's `/library/<slug>/` reader page links back
to its datasets via `[extra] hf_dataset` and `[extra] kaggle_dataset` fields
(rendered by `library-book.html` as "Available as a {licence} dataset on Hugging Face ·
Kaggle →" after the lede — the reader template does *not* render the page's
markdown body, so the links must be frontmatter fields, not body text). See
[frontmatter → Library book](/reference/frontmatter/).
