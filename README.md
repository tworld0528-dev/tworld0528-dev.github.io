# Your blog

A small Hugo site: essays, recent posts, RSS, dark mode, side notes and an optional email signup. It uses no JavaScript and no outside fonts.

## Put it online (GitHub Pages)

You need a free GitHub account and the GitHub Desktop app. You don't need to install Hugo.

1. In GitHub Desktop, choose **File > Add local repository**, pick this folder, and accept the offer to create a repository here. If it asks for a branch name, use `main`.
2. Click **Publish repository**. Untick "Keep this code private": free GitHub accounts can only use Pages with public repositories.
3. On github.com, open the repository and go to **Settings > Pages**. Set **Source** to **GitHub Actions**.
4. Open the **Actions** tab, choose **Publish site**, and click **Run workflow**. (The first automatic run fails if it started before step 3. That is expected.)
5. When the run turns green, open it to find your site's address.

After this, every change you push goes live by itself.

Because the repository is public, drafts in it can be read by anyone who looks there. Keep private drafts somewhere else.

## Make it yours

| To change | Edit |
|---|---|
| Site name, description, menu | `hugo.toml` |
| Home page introduction | `content/_index.md` |
| About page | `content/about.md` |
| Colours and fonts | the top of `assets/css/main.css` |
| Browser tab icon | `static/favicon.svg` |

The two guides in `content/posts` (`how-to-publish.md` and `formatting.md`) are marked as drafts, so they do not appear on the live site. Delete them whenever you like. Keep `_index.md`.

## Write a post

Add a `.md` file to `content/posts`. You can do this on github.com with **Add file > Create new file**. Start it with:

```yaml
---
title: Your title
date: 2027-01-05
description: One line shown under the title on the home page.
featured: true
draft: false
---
```

`featured: true` puts the post in the Essays list. A post with a future date appears the first time the site is rebuilt after that date.

## Turn on email signup

1. Create a Buttondown account.
2. Put your username in `hugo.toml`: `buttondown = 'yourname'`.

The signup box then appears on the home page and under each post. The site doesn't email posts by itself: send each one from Buttondown, or check whether your Buttondown plan can send from an RSS feed.

## Use your own domain

Set it in **Settings > Pages > Custom domain** and follow GitHub's DNS instructions, then run the workflow once more so links use the new address. Update `baseURL` in `hugo.toml` to match.

## Preview on your computer (optional)

Install Hugo 0.172.1 or later (https://gohugo.io/installation/), then run `hugo server -D` in this folder and open http://localhost:1313.
