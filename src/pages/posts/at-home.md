---
layout: ../../layouts/Page.astro
title: A blog on a shelf
date: "2026-12-18"
summary: What happens between saving a Markdown file and seeing it here in your browser?
---

The computer serving this page lives at home. If the power goes out, this post goes with it. For a personal blog, I can live with that.

This paragraph started as plain text in a Markdown file. Astro takes the file, wraps it in the layout I use for posts, and writes out a complete HTML page. It also picks up the title, date and short description for the front page.

That work happens once, when I publish. If a hundred people open the post, the web server hands out the same file a hundred times. There's no database to wake up and no JavaScript to run before you can read the first sentence.

My favourite part is how little it takes to keep a copy. The writing and the layout live together in a Git repository. If the computer on the shelf gives up, I can rebuild the blog somewhere else.
