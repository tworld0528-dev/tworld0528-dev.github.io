---
title: How to publish a post on this site
date: 2026-12-26T09:00:00+09:00
description: Create a file, write in Markdown, set draft to false. A sample post to delete before launch.
featured: true
draft: true
---
Every post is one text file in the `content/posts` folder. The file name becomes the web address, so `clear-thinking.md` is published at `/clear-thinking/`.

## Start a file

Copy this to the top of a new file and fill it in:

```yaml
---
title: Your title
date: 2027-01-05
description: One line shown under the title on the home page.
featured: true
draft: false
---
```

Then write the post underneath.

## What the settings do

| Setting | Effect |
|---|---|
| `description` | The line under the title in the Essays list, and in search results |
| `featured: true` | Adds the post to the Essays list on the home page |
| `draft: true` | Keeps the post off the live site |
| `date` | Sets the order. A post with a future date stays hidden until the site is next rebuilt after that date |

Every published post also appears under Recent, on the All posts page and in the RSS feed.
