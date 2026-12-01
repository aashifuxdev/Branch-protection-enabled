---
title: URLs and renaming
internalDescription: "How an article's address is formed, and what happens to it when the article moves."
tags:
  - readers
  - structure
labels:
  - sample-content
seo:
  title: URLs and renaming in a Document360 Lotus project
  description: "Where an article's address comes from, and what moving a page does to it."
display:
  toc: true
  outline: true
---

## Where an address comes from

A reader's URL is built from the article's place in the knowledge base, not from the repository path
directly — the two usually look alike, which is convenient and occasionally misleading.

> [!IMPORTANT]
> **A URL outlives the file that created it**
>
> Somebody has bookmarked it. Somebody has pasted it into a support reply that will be read in two
> years. A changed URL that returns nothing is a broken promise, and the cost lands on readers rather
> than on you.

## What changing a file name does

Renaming a file is two edits — the file, and its `path` in `d360.json` — and a third consideration:
the address readers already have.

| You change | Readers' existing links |
| :--- | :--- |
| The article's **title** only | Unaffected |
| Its **position** in the tree | Unaffected by the move itself |
| Its **file name** | The address derived from it changes |
| Its **category** | The address changes if the category is part of it |

> [!CAUTION]
> **Treat a rename as a content decision, not a tidy-up**
>
> Renaming `getting-started.md` to `start-here.md` because the second is nicer costs every reader who
> had the first. If the name is actively wrong, rename it and handle the redirect. If it is merely
> imperfect, leave it.

## Redirects

When a slug changes in Git — that is, when you rename the file — Document360 creates the redirect
from the old URL for you. You do not have to write it.

> [!IMPORTANT]
> **Redirect rules live in Document360, not in the repository**
>
> They are project-level, common to every workspace, and they take effect immediately. A redirects
> file committed to the repository is ignored, so redirects are not part of a pull request and are
> not restored by reverting a commit.

The rename itself is still worth doing in one change:

[d360]: # 'multi-level-list styles="decimal,lower-alpha"'

1. Decide whether the rename is worth it. Most are not.
2. If it is, make the rename in one change rather than several.
   1. The file, its `path` in the manifest, and any links to it from other articles.
   2. Search the repository for the old name before you finish — links between articles are plain
      Markdown links, so a text search finds all of them.
3. Check the old address resolves after the change has been published.

[d360]: # "/multi-level-list"

> [!TIP]
> **A repository makes link maintenance a text search**
>
> This is a genuine advantage of the Git-backed product type: every link to a renamed page is
> findable with one search, and fixable in one commit, reviewed as one change.

## Linking between articles

Link to the published address, not to the file:

```markdown
See [Front matter](/v1/docs/front-matter), or [Writing](/v1/docs/writing).
```

Articles are published flat at `/docs/<slug>` — no category segment, no file extension — and the
slug is the file name. So a link survives a reorganisation of the navigation: moving a page into
another category does not change its address.

[d360]: # 'callout kind="error"'

> **A repository path is not a link**
>
> `../writing/reuse.md` resolves when somebody browses the repository on GitHub, and returns nothing
> on your knowledge base site. It is the one link mistake that survives review, because a reviewer
> checking a pull request is reading the repository, where it works.

[d360]: # "/callout"

## Deleting a page

[d360]: # 'callout kind="error"'

> **A deleted page's address returns nothing, and that is the one case no redirect can fix for you**
>
> If the content has moved, redirect it. If it is genuinely gone, decide deliberately what readers
> arriving at the old address should see, rather than discovering it from a support ticket.

[d360]: # "/callout"

<details>
<summary>Does deleting the file delete the article?</summary>

The file is the article, so removing it from the repository removes the content. The node in
`d360.json` must go with it — a node pointing at a file that no longer exists is a position in the
tree with nothing behind it.

</details>

<details>
<summary>Can two articles share a URL?</summary>

No, and an attempt to create the collision is an error rather than a silent overwrite. Where two
articles genuinely cover the same address — a renamed page and its replacement — one of them is a
redirect, not an article.

</details>

[d360]: # 'snippet name="deleteMe"'
