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

| Page | Covers |
| :--- | :--- |
| [Categories and the manifest](categories-and-the-manifest.md) | Folders, category pages, and `d360.json` |
| [Front matter](front-matter.md) | Every key an article can carry |
| [URLs and renaming](urls-and-renaming.md) | How addresses are formed and what happens when you move a page |

## Two places, two jobs

> [!IMPORTANT]
> **The file system says what exists. The manifest says where it appears.**
>
> A file in a folder is an article in a category. Its *position* in the navigation comes from
> `d360.json`. Keeping those two ideas separate explains almost every structural question in this
> product.

## A worked example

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

[d360]: # 'snippet name="deleteMe"'
