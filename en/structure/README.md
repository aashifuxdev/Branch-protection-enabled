---
type: page
title: Structure
icon: 🧭
tags:
  - structure
  - writer
labels:
  - sample-content
seo:
  title: Structuring a Document360 Lotus project
  description: Categories, the manifest, front matter and URLs.
display:
  toc: true
---

How your knowledge base is arranged, and where each part of that arrangement is written down.

<div data-type="table-content"><table width="100%" class="editor360-table fit-width" borderstyle="solid" bordercollapse="collapse"><colgroup><col style="width: 50%;"><col style="width: 50%;"></colgroup><thead><tr><th colspan="1" rowspan="1" style="text-align: left"><p>Page</p></th><th colspan="1" rowspan="1" style="text-align: left"><p>Covers</p></th></tr></thead><tbody><tr><td colspan="1" rowspan="1" style="text-align: left"><p><a href="categories-and-the-manifest.md" translate="no">Categories and the manifest</a></p></td><td colspan="1" rowspan="1" style="text-align: left"><p>Folders, category pages, and <code>d360.json</code></p></td></tr><tr><td colspan="1" rowspan="1" style="text-align: left"><p><a href="front-matter.md" translate="no">Front matter</a></p></td><td colspan="1" rowspan="1" style="text-align: left"><p>Every key an article can carry</p></td></tr><tr><td colspan="1" rowspan="1" style="text-align: left"><p><a href="urls-and-renaming.md" translate="no">URLs and renaming</a></p></td><td colspan="1" rowspan="1" style="text-align: left"><p>How addresses are formed and what happens when you move a page</p></td></tr></tbody></table></div>

[d360]: # 'heading id="two-places-two-jobs"'

## Two places, two jobs

[d360]: # "/heading"
[d360]: # 'callout kind="warning" background="#fdf2ce" border="#7f6416"'

> **The file system says what exists. The manifest says where it appears.**
>
> A file in a folder is an article in a category. Its *position* in the navigation comes from
> `d360.json`. Keeping those two ideas separate explains almost every structural question in this
> product.

[d360]: # "/callout"
[d360]: # 'heading id="a-worked-example"'

## A worked example

[d360]: # "/heading"

```text
en/
├── start-here/
│   ├── README.md
│   └── your-first-change.md
└── writing/
    ├── README.md
    └── blocks.md
```

Two categories, each with a category page and an article. Whether *Writing* appears above or below
*Start here* is decided by the order of their nodes in `d360.json`, not by anything on disk.

<div data-snippet="deleteMe" contenteditable="false" translate="no" class="fr-deletable" id="blocksnippet">{{snippet.deleteMe}}</div>
