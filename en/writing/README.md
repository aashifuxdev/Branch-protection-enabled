---
type: page
title: Writing
icon: ✍️
tags:
  - editor
  - writer
labels:
  - sample-content
seo:
  title: Writing in a Document360 Lotus project
  description: The editor, the blocks available to you, and how to reuse content.
display:
  toc: true
---

<div data-type="table-content"><table width="100%" class="editor360-table fit-width" borderstyle="solid" bordercollapse="collapse"><colgroup><col style="width: 50%;"><col style="width: 50%;"></colgroup><thead><tr><th colspan="1" rowspan="1" style="text-align: left"><p>Page</p></th><th colspan="1" rowspan="1" style="text-align: left"><p>Covers</p></th></tr></thead><tbody><tr><td colspan="1" rowspan="1" style="text-align: left"><p><a href="the-editor.md" translate="no">The editor</a></p></td><td colspan="1" rowspan="1" style="text-align: left"><p><span data-variable="editorName" contenteditable="false" translate="no" class="fr-deletable" id="blockvariable">{{variable.editorName}}</span>, and what it writes to disk</p></td></tr><tr><td colspan="1" rowspan="1" style="text-align: left"><p><a href="blocks.md" translate="no">Blocks</a></p></td><td colspan="1" rowspan="1" style="text-align: left"><p>Every block you can add, and what each becomes in Markdown</p></td></tr><tr><td colspan="1" rowspan="1" style="text-align: left"><p><a href="reuse.md" translate="no">Reuse</a></p></td><td colspan="1" rowspan="1" style="text-align: left"><p>Snippets, variables and glossary terms</p></td></tr></tbody></table></div>

[d360]: # 'heading id="one-thing-worth-knowing-before-you-start"'

## One thing worth knowing before you start

[d360]: # "/heading"

Your article is a Markdown file, and the blocks you insert are written into that file in a specific
form. You do not have to think about it — but when you look at a diff, or edit a file outside the
portal, it helps to know that the form is deliberate and that keeping it is what stops the editor
rewriting your file later.

[d360]: # 'callout kind="info" background="#ddf7ff" border="#006a8a"'

> **Write in the editor, read the Markdown when you are curious**
>
> Nobody needs to learn the syntax to use this product. The reason these pages show it at all is
> that in a Git-backed project you will eventually see a diff, and an unexplained diff is unsettling.

[d360]: # "/callout"
[d360]: # 'heading id="the-shape-of-an-article"'

## The shape of an article

[d360]: # "/heading"

Every article is front matter, then content:

```markdown
---
title: The article's title
tags:
  - writer
---

Content starts here.
```

Front matter carries the metadata — title, tags, SEO, display options. See
[Front matter](../structure/front-matter.md) for the full set of keys.

<div data-snippet="deleteMe" contenteditable="false" translate="no" class="fr-deletable" id="blocksnippet">{{snippet.deleteMe}}</div>
