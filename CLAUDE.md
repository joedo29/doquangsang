# Project notes for Claude

The doquangsang.com site: static Astro, hosted on Vercel, code on GitHub (`joedo29/doquangsang`).
Production: https://doquangsang.vercel.app/ (Vercel deploys `main` automatically).

## Git workflow: standing instruction from the owner
After every change, without asking first:
1. Run `npm run build` and make sure it passes.
2. Commit with a clear message.
3. Push the working branch to GitHub.
4. Open a pull request into `main` (or update the open one).
5. Merge the PR into `main`. Vercel deploys `main` to production.

Don't merge if the build fails. Fix it first, or report it to the owner.

## Layout
- Blog posts: `src/content/posts/*.md` (frontmatter + HTML body; URLs are `/blog/<slug>`)
- Homepage content: `src/data/home.json`
- Images: `public/images/`
- Styles: `src/styles/global.css`; homepage-specific styles live in `src/pages/index.astro`
