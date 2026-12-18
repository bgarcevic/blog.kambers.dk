# Kambers

A personal blog built with Astro. Use Node 24 LTS and npm.

Run `npm ci` and `npm run dev` for local editing. Copy
`src/pages/posts/at-home.md` to a new filename in the same folder.
Keep the layout field, use a quoted YYYY-MM-DD date, and edit the title,
summary and body. Every Markdown file there is published.

Run `npm run build` and `npm run preview` to check the static site.

## Automatic deployment

Every push to `main` starts **Build and publish** in GitHub Actions. Only
the generated static site goes to the managed `site-build` branch. Do not
edit that branch. Keep secrets and private files out of the repository.

The server checks for a successful build of the current main commit every
minute. It switches the whole site at once and retains the previous release.
If a build fails, check the Actions log. Fix the issue on main or rerun
the workflow for the latest commit. To roll back, revert the unwanted
change on main and push. A successful Actions run confirms publication
to GitHub. Allow another minute for the server to pick it up.

[View build status and logs](https://github.com/bgarcevic/blog.kambers.dk/actions/workflows/publish.yml)
