# doquangsang.com

The personal site of Do Quang Sang (philosophy essays, quotes, poems, the Zezro book and community projects), moved off Strikingly to a static [Astro](https://astro.build) site hosted on Vercel.

**Live (Vercel):** https://doquangsang.vercel.app/

## Develop

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # static output in dist/
```

## Where the content lives

| What | File |
| --- | --- |
| Blog posts (65) | `src/content/posts/*.md`: frontmatter (title, date, description, cover, pinned) plus an HTML body |
| Homepage text: hero quote, quotes gallery, poems, Zezro, projects, contact, social links | `src/data/home.json` |
| Images (all downloaded from the old site) | `public/images/` |

To add a post, create a new `.md` file in `src/content/posts/` with the same frontmatter fields. URLs stay the same as on the old site (`/blog/<slug>`).

## Deploy (Vercel)

The Vercel project is connected to this repo. Every push to `main` deploys to production at https://doquangsang.vercel.app/, and every pull request gets its own preview URL.

1. To go live, add `doquangsang.com` and `www.doquangsang.com` under **Settings → Domains** and point DNS at Vercel.

## Notes

- **Contact form (Formspree)**: create a form at formspree.io with quangsangdo@gmail.com as the recipient, then paste its form ID (the part after `/f/` in the endpoint, e.g. `xyzabcd`) into `contact.formspreeId` in `src/data/home.json`. Until an ID is set, the form opens the visitor's email app instead.
- **Zezro book**: the download button still links to the existing Dropbox PDF.
