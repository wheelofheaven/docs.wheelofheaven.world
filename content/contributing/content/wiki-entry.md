+++
title = "Wiki Entry"
description = "Writing a wiki entry — frontmatter, structure, sourcing, terminology, and editorial register."
weight = 10
+++

A wiki entry is a reference-style definition of a term, figure, place,
text, motif, or concept. Encyclopedia entries — *not* essays.

Wiki entries live at `data-content/wiki/{slug}.md` and serve at
`https://www.wheelofheaven.world/wiki/{slug}/`. Translations mirror the
structure under `data-content/{lang}/wiki/{slug}.md`.

## Anatomy

```toml
+++
title = "Elohim"
description = "Biblical Hebrew term for the creators of life on Earth — plural noun translated as 'those who came from the sky.'"
template = "wiki-page.html"
toc = true

[extra]
claim_type = "direct"
editorial_pass = "2026-05"
category = "Core Concepts"
alternative_names = ["Aluhim", "Eloah (singular)"]
see_also = [
    { title = "Yahweh", path = "/wiki/yahweh/" },
    { title = "Council of Eternals", path = "/wiki/council-of-the-eternals/" }
]
external_links = [
    { title = "Elohim — Wikipedia", url = "https://en.wikipedia.org/wiki/Elohim" }
]
references = [
    { id = "the-book-which-tells-the-truth", locator = "Chapter 1" },
    { id = "a-hebrew-and-english-lexicon-of-the-old-testament" }
]
+++

**Elohim** (Hebrew: אֱלֹהִים) is a Hebrew word traditionally translated as
"God" but plural in form. It occurs more than two thousand times in the
Hebrew Bible, usually with a singular verb when it refers to the God of
Israel.

## Etymology

The word combines a root meaning "to ascend" or "to come from above"
with a plural ending. The singular form *Eloah* appears in older biblical
texts...

## Interpretation

Mesopotamian texts describe similar collective creator-figures...

## In Wheel of Heaven

Wheel of Heaven reads the Elohim as a civilization of advanced
designers...

## See also

- [Yahweh](@/wiki/yahweh.md)
- [Council of Eternals](@/wiki/council-of-eternals.md)
```

## Frontmatter — required fields

| Field | Type | Notes |
|---|---|---|
| `title` | string | Under 60 chars |
| `description` | string | 150–160 chars; appears in search results and as the opening definition snippet |
| `template` | string | Always `"wiki-page.html"` |

## Frontmatter — `[extra]` fields

| Field | Type | Notes |
|---|---|---|
| `claim_type` | `"direct"` \| `"framework"` \| `"inferred"` \| `"speculative"` | Required on new entries. See [Editorial Passes](@/contributing/content/editorial-passes.md) and below. |
| `editorial_pass` | `"YYYY-MM"` | Date code of the editorial campaign that last fundamentally rewrote this entry |
| `category` | string | One of the established categories (Core Concepts, Texts, Figures, etc.) |
| `alternative_names` | string[] | Other names this entry is known by — searched and surfaced |
| `see_also` | object[] | Internal links to closely-related wiki entries |
| `external_links` | object[] | Outbound references (Wikipedia, papers, etc.) |
| `references` | object[] | Sources cited in the body. Prefer stable `data/sources.json` IDs: `{ id = "sefaria", note = "...", locator = "Genesis 1:26" }`. The `cite` Markdown component uses the same ID so the inline marker lands on the correct reference. Legacy title/url records remain valid while new source records are being added. |

## Reference anchors

On wiki pages, the visible citation marker and the reference list entry
share the same identifier. That means a citation written as
`cite(id="sefaria")` lands on the entry rendered from
`[[extra.references]]` with `id = "sefaria"`.

Use stable source IDs whenever the source already exists in
`data/sources.json`. If a source has not been registered yet, keep using a
legacy title/url record for the time being and convert it later.
When the ID exists, the rendered reference entry links to the local
source page for the current language: `/sources/{id}/` for English and
`/{lang}/sources/{id}/` for translated shells. Those pages also show the
reverse `Cited by` list.

## An encyclopedia article first

An entry reads like a good encyclopedia article on its subject, with a light Wheel of Heaven touch.

- The opening and the body are neutral and about the subject.
  A reader who has never heard of Wheel of Heaven finds nothing strange in them.
- Headings are conventional: Name, Contents, Date, Textual history, Interpretation, Reception.
- The Wheel of Heaven reading has one short section near the end, usually 100 to 200 words, titled "In Wheel of Heaven".
  Elsewhere a brief touch is allowed where it helps, such as noting the word *Elohim* behind "God".
- The page does not talk about itself: no "the project", "this entry", "our translation", editorial method or internal open questions.
  Translation credits and access notes stand in the references.

This standard was adopted in December 2026.
It applies to new entries and full rewrites; older entries are measured against it when they are next rewritten.
An entry that meets it carries `editorial_pass = "2026-12"`.

## Structure

Not every entry uses every section. Drop what doesn't apply.

1. **Opening**: two to four paragraphs that can be read alone.
   The first says what the subject is, where and when it comes from, and why it matters.
2. **Name and terms**: original script, transliteration, literal meaning, other names.
3. **The primary evidence**: quote the text, then say what the words do. This is the longest part.
4. **Witnesses and dating**: which manuscripts or tablets survive, how old they are, what is lost.
5. **Setting and parallels**: with the differences stated as fully as the likenesses.
6. **Reception**: how later traditions used the subject, each in its own voice.
7. **Interpretation**: the scholarly debate, each position at full strength, and what remains uncertain.
8. **In Wheel of Heaven**: what the Raëlian books say, with chapter and paragraph, and how that differs from the ancient text.
9. **See also** and **References**: from the frontmatter.

Length follows the evidence.
A major text, figure or cycle normally needs 3,000 to 4,500 words. Padding is a fault.

### Evidence

- Quote the Wheel of Heaven translation first, then a public-domain translation, always named in the references.
- Check quotations by script against the library text. Brackets and question marks in a translation stay in the quotation.
- Every factual paragraph has a citation or a passage link.
- Record access honestly. A work nobody opened is marked as cited through another, or as further reading.
- Before writing that the Raëlian books are silent, search all three books for the subject and its themes, and read the neighbouring paragraphs.
- A fresh reviewer checks the facts before the entry is shown.

### Opening definition: stand-alone test

The first paragraph gets pulled out as the summary in search results, AI
snippets, and the entry's `data-ai-summary` block. Test it by reading it
without the page title. If it doesn't make sense, rewrite it.

Good:

> **Elohim** (Hebrew: אֱלֹהִים) is a Hebrew word traditionally translated
> as "God" but plural in form…

Bad:

> They are an advanced civilization that created humanity in laboratories.

(Who are "they"? The page title doesn't ride along into the snippet.)

## Voice and register

The wiki is **scholarly, accessible, and stance-aware**. Three rules:

### Distinguish the source report from the hypothesis

An attributed source report can state directly what a text says:

> The Messages describe the Elohim creating humanity in laboratories.

A proposition about events must identify the project's hypothesis and its support:

> Wheel of Heaven investigates whether a human-like civilization engineered terrestrial life.

The [independent-inquiry stance](@/contributing/content/independent-inquiry.md) applies to all source families.

### Hard sentences of "The Keys"

Some sentences of "The Keys" (chapter 3 of *Extraterrestrials Took Me to Their Planet*) are hard ones.
They are never presented as advice for today.
Wherever a page quotes one, Wheel of Heaven's own view stands beside it.

### Comparative claims stay hedged

When reaching across traditions:

> The Mesopotamian *Atrahasis* describes a similar reset narrative…
>
> Bahá'í authoritative texts present progressive revelation in their own
> terms, which converge with the canon at…

### Scientific claims stay measured

> Current genetic evidence is consistent with…
>
> Mainstream archaeology dates this to…

Never *"science is wrong about…"* — present alongside, distinguish what
science establishes from what it speculates.

For the full register/voice guide, see
[`.claude/rules/content-editing.md`](https://github.com/wheelofheaven/.claude/blob/main/rules/content-editing.md)
in the parent repo.

## Sourcing — the six-source minimum

Every new wiki entry requires at least six relevant sources.
Choose appropriate primary texts or observations, scholarship, scientific or historical context, comparative material and serious criticism.
A source belongs because it bears on the question; a Raëlian citation is not compulsory for an unrelated subject.
Sources from one dependent tradition do not count as independent confirmations.
Existing entries from before 2026-04 retain their grandfathered status.

## Claim type

Every entry declares its epistemic status in `[extra]`:

| Value | Meaning | Example |
|---|---|---|
| `direct` | Explicit in a primary source, or describing project/method, or scientifically established | "The precession of the equinoxes is observable since Hipparchus" |
| `framework` | An adopted, revisable Wheel of Heaven premise; no source authority exempts it from testing | "The Elohim are an extraterrestrial civilization" |
| `inferred` | A reasonable reading of a source, not literally stated | "The Sumerian Anunnaki and the biblical Nephilim describe overlapping figures" |
| `speculative` | Interpretive synthesis going beyond any single source | "Genesis as engineering log" |

Pick the value that describes the *main* claim of the entry. See
[Editorial Passes](@/contributing/content/editorial-passes.md) for the
fuller framing. The value is metadata and is not shown on the page.
Readers see labels on single statements instead, set with the
[`claim` Markdown component](@/components/shortcodes/claim.md).

## Terminology — get the core terms right

| Term | Use | Avoid |
|---|---|---|
| Elohim | Always capitalize; plural ("the Elohim were…") | "aliens", "gods" |
| Yahweh | The Elohim president | "God" (except in direct quotes) |
| Raëlism / Raëlian | Note the diaeresis (ë) | "Raelism" |
| Ancient astronaut theory | Academic term | "ancient aliens" (pop-culture) |
| Genesis | Italicize the book; not "The Bible" generically | |
| Nephilim | "the fallen ones"; add Hebrew context | |

The full terminology table lives in
[`.claude/rules/content-editing.md`](https://github.com/wheelofheaven/.claude/blob/main/rules/content-editing.md).

## Workflow

```sh
cd data-content
git checkout -b feature/wiki-{slug}

# create the file
$EDITOR wiki/{slug}.md

# validate locally
python scripts/validate.py

# commit
git add wiki/{slug}.md
git commit -m "Add wiki entry: {Title}"
git push -u origin feature/wiki-{slug}
```

Open a PR; CI validates frontmatter, link targets, and translation
coverage. After merge, bump the `content/` submodule pointer in `www`
and the same in `api`:

```sh
cd www.wheelofheaven.io
git submodule update --remote content
git add content
git commit -m "Update content submodule"
git push
```

## Quality checklist before opening a PR

- [ ] Title under 60 characters
- [ ] Description 150–160 characters
- [ ] Opening paragraph stands alone (passes the "no title" test) and is neutral
- [ ] One short "In Wheel of Heaven" section; no self-reference elsewhere
- [ ] Quotations checked by script against the library
- [ ] `claim_type` set in frontmatter
- [ ] `editorial_pass` set to current pass if writing fresh under
      current framing
- [ ] All claims have citations or links
- [ ] Key terms link to other wiki entries
- [ ] Six-source minimum where reachable
- [ ] No broken `@/path.md` links
- [ ] Alternative viewpoints (scholarly + critical) acknowledged
- [ ] Terminology table followed
