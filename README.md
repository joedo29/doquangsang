# doquangsang.com

The personal site of Do Quang Sang (philosophy essays, quotes, poems, the Zezro book and community projects), moved off Strikingly to a static [Astro](https://astro.build) site hosted on Vercel.

## Develop

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # static output in dist/
```

## Where the content lives

| What | File |
| --- | --- |
| Blog posts (20) | `src/content/posts/*.md`: frontmatter (title, date, description, cover, pinned) plus an HTML body |
| Homepage text: hero quote, quotes gallery, poems, Zezro, projects, contact, social links | `src/data/home.json` |
| Images (all downloaded from the old site) | `public/images/` |

To add a post, create a new `.md` file in `src/content/posts/` with the same frontmatter fields. URLs stay the same as on the old site (`/blog/<slug>`).

## Deploy (Vercel)

1. On vercel.com, go to **Add New → Project** and import the `doquangsang` GitHub repo.
2. Leave the defaults (Vercel detects Astro). Every push to `main` deploys to production, and every pull request gets a preview URL.
3. To go live, add `doquangsang.com` and `www.doquangsang.com` under **Settings → Domains** and point DNS at Vercel.

## Notes

- **Contact form**: it currently opens the visitor's email app with the message filled in, addressed to quangsangdo@gmail.com. To have messages delivered straight to the inbox instead, connect a form service (Formspree, Web3Forms or Resend).
- **Zezro book**: the download button still links to the existing Dropbox PDF.
