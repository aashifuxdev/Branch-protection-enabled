---
title: Categories and the manifest
internalDescription: Folders as categories, the three category page types, and how d360.json places everything.
tags:
  - git
  - structure
labels:
  - sample-content
seo:
  title: Categories and d360.json in a Document360 Lotus project
  description: How folders, category pages and the navigation manifest fit together.
display:
  toc: true
  outline: true
---

## A folder is a category

Each folder under your language directory is a category, and its `README.md` is the category's own
page. The `type` key in that page's front matter decides what kind of category it is.

[d360]: # 'table border="all" striped="true"'

| `type` | Behaves as | Use when |
| :--- | :--- | :--- |
| `page` | A category with its own content | The category deserves an introduction |
| `index` | A category that goes straight to its first article | The category is a grouping, not a subject |
| *omitted* | A folder with no page of its own | Readers should never land on the category itself |

[d360]: # "/table"

> [!TIP]
> **Give a category its own page when readers arrive at it from search**
>
> They will. A category page that explains what is in the category and what order to read it in is
> doing real work; one that repeats the article titles below it is not.

## The manifest places everything

`d360.json` is the single file that decides the shape of your navigation.

```json lineNumbers
{
  "serializerVersion": 1,
  "languages": [{ "code": "en", "default": true }],
  "nodes": [
    {
      "paths": [{ "langs": ["en"], "path": "structure/README.md" }],
      "children": [
        { "paths": [{ "langs": ["en"], "path": "structure/front-matter.md" }] }
      ]
    }
  ]
}
```

| Key | Means |
| :--- | :--- |
| `serializerVersion` | The format version of this file |
| `languages` | Which languages exist, and which is the default |
| `nodes` | The tree, in order |
| `paths` | Which file each node is, per language |
| `children` | The nodes nested under this one |

> [!IMPORTANT]
> **Order in the file is order in the navigation**
>
> There is no separate sort order and no numeric weight to maintain. Reordering the navigation is
> reordering the nodes, which is an ordinary edit with an ordinary diff.

## Reordering and moving

[d360]: # 'multi-level-list styles="decimal,lower-alpha"'

1. **To reorder** — move the node within its parent's `children`. Nothing on disk changes.
2. **To move a page to another category** — move the node to the other parent, and move the file to
   the other folder.
   1. Both steps. A node whose `path` does not exist is a page the tree points at and cannot find.
3. **To rename a file** — rename it on disk and update its `path`.

[d360]: # "/multi-level-list"

[d360]: # 'callout kind="error"'

> **A file renamed on disk and not in the manifest leaves the tree**
>
> The article still exists and readers can no longer reach it, which is worse than deleting it,
> because nothing announces it. This is the single most common structural mistake in a Git-backed
> docs project.

[d360]: # "/callout"

## Multiple languages

A node's `paths` carries one entry per language, each pointing at that language's file:

```json
"paths": [
  { "langs": ["en"], "path": "structure/front-matter.md" },
  { "langs": ["de"], "path": "struktur/frontmatter.md" }
]
```

The path is language-relative, so the German file lives under `de/` and may have a translated file
name. One node, one position in the tree, one file per language.

> [!NOTE]
> **A missing translation is not a missing page**
>
> A node with no entry for a language falls back to the default language rather than disappearing, so
> a partially translated knowledge base is still navigable.

## Depth

The format nests as deeply as you nest the `children`. Readers, on the other hand, do not — three
levels is about the limit of what anybody navigates.

> [!CAUTION]
> **Deep trees hide content from the people who need it**
>
> A page four levels down is found by search or not at all. If a category needs four levels, it is
> usually two categories.

[d360]: # 'snippet name="deleteMe"'
