# What it is for

His personal website, live at the address in `public/CNAME`. It says who he is, where he works, what he has built and how to reach him.

## Who uses it
- People who may want to hire him or work with him. The CV is written for job applications in Finland.
- People who follow a link from GitHub or LinkedIn to see one project.
- AI assistants, which read `/llms.txt`, and feed readers, which read `/rss.xml`.
- They come from a phone as well as a computer. The site has its own layout for narrow screens.

## What matters most
- Every claim is true, and says what his own part was. SIGI is "I built most of it", Futura is a diploma project and not a trading system.
- The state of each project is right: in daily use, open source or retired.
- The same facts agree everywhere. They stand in several places: the home page, `src/data/projects.json`, the project's own page, the CV and `/llms.txt`. A change to one means a look at the others.
- Age, years of work and the skills on the home page and CV come from `src/lib/profile.ts`, so they do not go stale. `/llms.txt` has its own skills line.
- The CV is one page that people and application software can both read. `cv.pdf` is printed from `/cv/` on every build, never made by hand.

## What it is not
- Not a shop, an app or a place to sign in. There is no server behind it, only finished pages.
- Not the company's website, and not the manual for his projects. Their code lives elsewhere.
- Not a full blog yet: the pages for it are there, but no post is in the project so far.
