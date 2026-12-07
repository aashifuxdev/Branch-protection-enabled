---
type: page
title: Review and publishing
icon: 🚦
tags:
  - git
  - publishing
labels:
  - sample-content
seo:
  title: Review and publishing in a Document360 Lotus project
  description: Branches, review, publishing, and what happens when two people edit at once.
display:
  toc: true
---

This is the part of the product that differs most from the editor-first product type, and the part
worth understanding properly.

<div data-type="table-content"><table width="100%" class="editor360-table fit-width" borderstyle="solid" bordercollapse="collapse"><colgroup><col style="width: 50%;"><col style="width: 50%;"></colgroup><thead><tr><th colspan="1" rowspan="1" style="text-align: left"><p>Page</p></th><th colspan="1" rowspan="1" style="text-align: left"><p>Covers</p></th></tr></thead><tbody><tr><td colspan="1" rowspan="1" style="text-align: left"><p><a href="branches-and-review.md" translate="no">Branches and review</a></p></td><td colspan="1" rowspan="1" style="text-align: left"><p>Where your work lives before it is published</p></td></tr><tr><td colspan="1" rowspan="1" style="text-align: left"><p><a href="publishing.md" translate="no">Publishing</a></p></td><td colspan="1" rowspan="1" style="text-align: left"><p>How a change reaches readers</p></td></tr><tr><td colspan="1" rowspan="1" style="text-align: left"><p><a href="when-two-people-edit.md" translate="no">When two people edit</a></p></td><td colspan="1" rowspan="1" style="text-align: left"><p>Conflicts, and why they are not a failure</p></td></tr></tbody></table></div>

[d360]: # 'heading id="the-shape-of-it"'

## The shape of it

[d360]: # "/heading"

```mermaid
flowchart LR
  A[Write on a branch] --> B[Save to branch: a commit]
  B --> C[Review]
  C --> D[Merge]
  D --> E[Publish]
  E --> F[Readers]
```

[d360]: # 'callout kind="warning" background="#fdf2ce" border="#7f6416"'

> **Saving is not publishing**
>
> In an editor-first product the two can be the same moment. Here, Save keeps a draft in Document360,
> Save to branch puts your work in the repository, and readers see nothing until it is published. Everything in this section is about the
> distance between those two events, which is deliberate — it is where review happens.

[d360]: # "/callout"
[d360]: # 'heading id="why-a-branch"'

## Why a branch

[d360]: # "/heading"

Because a change that is not finished still needs saving. A branch lets you save a half-written
article without that half-written article being visible to anybody who is not looking for it.

[d360]: # 'callout kind="info" background="#ddf7ff" border="#006a8a"'

> **Every writer sees which branch they are on**
>
> The branch is not hidden from people who would rather not think about Git. It is shown because
> knowing where your work is, is part of knowing whether it is safe.

[d360]: # "/callout"

<div data-snippet="deleteMe" contenteditable="false" translate="no" class="fr-deletable" id="blocksnippet">{{snippet.deleteMe}}</div>
