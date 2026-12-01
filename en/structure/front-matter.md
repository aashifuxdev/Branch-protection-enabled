---
title: Front matter
internalDescription: Every front-matter key, in canonical order, and the rules about writing them.
tags:
  - structure
  - writer
labels:
  - sample-content
seo:
  title: Article front matter in Document360
  description: The complete key list, the fixed order, and what each key does.
display:
  toc: true
  outline: true
---

The YAML block at the top of every article carries its metadata.

```markdown
---
title: Front matter
tags:
  - structure
display:
  toc: true
---

The article's content starts here.
```

## The keys, in order

The order is fixed. Document360 writes them in this sequence, and keeping that order means a saved
file does not differ from a hand-written one.

[d360]: # 'table border="all" striped="true"'

| # | Key | Carries |
| ---: | :--- | :--- |
| 1 | `guid` | A legacy key: Document360 does not write it and does not read it as identity. **Only an API reference README carries one**, the API definition's id |
| 2 | `replicaOf` | The article this one replicates |
| 3 | `type` | `page`, `index` or `api-reference` on a category's README |
| 4 | `title` | The article's title |
| 5 | `internalDescription` | A note for your team; never shown to readers |
| 6 | `icon` | The glyph beside the title |
| 7 | `hidden` | Whether the article is hidden from navigation |
| 8 | `tags` | Tag **names** |
| 9 | `labels` | Label **names** |
| 10 | `seo` | `title`, `description` and related search-engine metadata |
| 11 | `search` | `exclude`, to keep a page out of search, plus `excludeAi` and `excludeExternal` |
| 12 | `display` | `toc`, `outline` and other presentation options |
| 13 | `feedback` | `voting`, and related reader-feedback options |
| 14 | `status` | `indicator`, `expiresAt`, `deprecated`, `deprecatedText` |
| 15 | `relatedArticles` | Links to related articles |
| 16 | `twoWayLink` | A reciprocal link |
| 17 | `attachments` | Files attached to the article |
| 18 | `customFields` | Whatever your project has defined |

[d360]: # "/table"

## Three rules

> [!IMPORTANT]
> **Tags and labels are names, never ids**
>
> `labels: [Sample content]`, not `labels: [sample-content]`. An id is meaningless to somebody
> reading the repository and unresolvable in a pull request, so the format uses the name and the
> import maps it back — or reports that it cannot.

> [!NOTE]
> **Booleans are written only when they differ from the default**
>
> A file that omits `feedback.voting` is not a file with voting switched off — the stored default
> applies. Writing every boolean explicitly produces noisier diffs and no extra certainty.

> [!WARNING]
> **An ordinary article carries no `guid`**
>
> Document360 does not write one and does not read it as identity: an article's identity is its path
> in the repository, and for a pure rename its content too. The one exception the format requires is an API
> reference README, where the `guid` is the id of the API definition it describes — there the value
> is meaningful and must be stated.

## Keys worth using deliberately

| Key | Worth setting when |
| :--- | :--- |
| `internalDescription` | The next writer needs context the reader does not |
| `search.exclude` | A page exists for one audience arriving by link |
| `display.outline` | The page is long enough that a reader needs the outline |
| `status.expiresAt` | The content has a review date somebody should be held to |
| `hidden` | The page is real but not yet ready to be found |

> [!TIP]
> **`status.expiresAt` is the most under-used key here**
>
> A review date in the file is a review date in your repository, visible to everyone and diffable.
> It beats a spreadsheet of review dates that nobody opens.

## What happens if you get it wrong

<details>
<summary>An unknown key</summary>

Keys outside the list above are not part of the format. Document360 does not invent meaning for them,
and they are not a place to store your own metadata — `customFields` is.

</details>

<details>
<summary>Keys in the wrong order</summary>

The content is still read correctly. What you lose is the guarantee that saving the article produces
no diff, because the next save rewrites the block in canonical order — which looks like a change
nobody made.

</details>

<details>
<summary>A tag that does not exist</summary>

The import reports it rather than creating it silently. Tags are defined in
`.document360/tags.json`, and an article referring to a tag that is not there is a mistake worth
being told about.

</details>

[d360]: # 'snippet name="deleteMe"'
