# Kambers

A personal blog built with Astro. Use Node 24 LTS and npm.

Run `npm ci` and `npm run dev` for local editing. Copy
`src/pages/posts/at-home.md` to a new filename in the same folder.
Keep the layout field, use a quoted YYYY-MM-DD date, and edit the title,
summary and body. Every Markdown file there is published.

Run `npm run build` and `npm run preview` to check the static site.
Deploy only the contents of `dist/` to the static web root.
Pushing to GitHub alone does not deploy. Keep credentials and server
configuration outside this repository.
