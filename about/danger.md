# What is dangerous here, and what is not

## Dangerous
- **Merging publishes.** What reaches `main` is built and goes live for everyone. It can be corrected, but search engines, AI assistants and people may already have a copy.
- **A wrong claim about him.** Employers read this. Never invent or round up a job, date, award, language level or his part in something.
- **Drafts getting out.** Projects and posts marked `draft` are not public yet. Drafts show with `astro dev` or `SHOW_DRAFTS=1`, so never publish a build made with that. Removing a `draft` mark is publishing, and that is his decision.
- **His employer.** Only what the site already says about the company and SIGI is known to be fine in public. Nothing internal, no customers, no machine data.
- **The web address.** `public/CNAME` and `site` in `astro.config.mjs` belong together. Without them the site is not found at its address, and links in the feed and previews break. Renaming a page breaks links others have saved.

## Private
- His full date of birth is in `src/lib/profile.ts` only to work out his age. The site shows the age, the CV shows neither.
- That he is open to moving to Finland stands only on the CV. Do not carry it over to other pages.
- Already public, no need to hide: his name, photo, email address, employer, school, GitHub and LinkedIn.

## Not dangerous
- There are no visitors' accounts, forms, cookies, payments or stored data, so nothing of theirs can be lost or leaked. The only outside thing the pages load is Google Fonts.
- There are no keys or passwords in the project.
- Text, colours, spacing and layout: a mistake is put right with the next change.
- `dist/`, `.astro/` and `node_modules/` are made again by a build or an install.
- A failed build does not take the site down, the last good version stays up.
- "No Chrome found" on his own machine only skips `cv.pdf`. The published build has to have Chrome and stops without it.
