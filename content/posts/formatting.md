---
title: Formatting you can use in a post
date: 2026-12-25T09:00:00+09:00
description: Side notes, quotes, images, tables and code. A sample post to delete before launch.
featured: true
draft: true
---
Posts are written in Markdown. Wrap words in asterisks for *emphasis*, double them for **strong emphasis**, and write links as `[words](https://example.com)`.

## Side notes

A side note holds a detail that would slow the main text down.{{< note >}}On a wide screen this sits in the margin. On a phone, tap the number to open it.{{< /note >}} Type one like this:

```text
Main text.{{</* note */>}}The extra detail.{{</* /note */>}}
```

## Quotes and lists

> Start a line with a greater-than sign to set it as a quotation.

- Start a line with a hyphen for a list item
- Start it with `1.` for a numbered list

## Images

Put the picture in the `static/images` folder, then add it with a description for readers who can't see it:

```markdown
![A whiteboard covered in notes](/images/whiteboard.jpg)
```
