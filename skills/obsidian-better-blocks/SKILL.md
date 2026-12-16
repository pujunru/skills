---
name: obsidian-better-blocks
description: Use when writing or revising Obsidian notes with linear workflows, handoffs, numbered sections, or key decisions that benefit from Better Blocks. Also use for explicit Better Blocks requests. Skip unrelated Markdown and verbatim captures.
---

# Obsidian Better Blocks

Read the surrounding note first. Preserve its language, facts, frontmatter, headings, links, block IDs and numbering. Choose the smallest block that helps a reader answer a question. Leave simple prose alone.

For automatic use, check that the target vault enables `better-blocks` in its community plugin settings. If unavailable or targeting portable Markdown, use an ordinary list, heading or native callout. An explicit request for [Better Blocks](https://github.com/pujunru/better-blocks) syntax can be answered directly. Leave settings unchanged.

## What happens next?

Use short parallel verbs for a real sequence. Keep alternatives, loops and concurrent paths in prose or a branching diagram.

```better-block-process-flow
Draft → Review → Publish
1. Send the draft to an editor.
2. Publish only after approval.
```

Numbers label the gaps between steps. For N steps use only 1 through N−1. Never number the steps themselves. For details, put each step at the left margin, indent its details, and put the outgoing handoff immediately below them.

```better-block-process-flow
Collect photos
  Keep the originals
→ Choose one image for each month
Build calendar
  Check **dates** against the source
→ Approve the proof
Print
```

A leading arrow labels the next gap. A trailing handoff after the last step disappears. Arrows inside a step split it. Use only **bold** and inline code for formatting here. Keep navigable links in surrounding Markdown.

## Where does a new section start?

Use a divider for a visual break in a numbered series. Follow nearby numbering, including nested levels such as 2.1 and 2.2. Keep the entire marker on one line. Preserve real headings for the outline and heading links.

```better-block-divider
2.1 Print preparation
```

## What should the reader remember?

Highlight one supported decision, exception or consequence. Use an optional number and a short title on the first line. The remaining lines render as Obsidian Markdown.

```better-block-callout
01 Keep the originals
Edit a copy so the first export can be reproduced.
See [[Photo archive]] for the source files.
```

Use links that exist in the target vault. Keep tasks and metadata used by indexing tools outside code fences.

## Check the edit

Reopen the changed passage. Check matching fences, unindented step titles, handoff alignment after reordering, and adjacent numbering. Ensure no caveat or linked heading was lost. If a preview is available, check Reading view for wrapping and missing labels. Distinguish source checks from visual verification.
