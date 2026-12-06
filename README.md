# 2Gether - HCI project site

A small React + Vite site for tracking our HCI project: **2Gether**, a mobile
app for finding, creating and joining local sports events with people at a
similar skill level, plus a lightweight social and gamification layer
(achievements, streaks, shared photos).

> The project name lives in `src/data/site.js` - the header and footer follow
> it. The browser tab title is set in `index.html`. The logo is
> `src/assets/logo.png`, rendered by `src/components/Logo.jsx` and used as the
> favicon.

The site has a page for each of the six project stages, a product brief with the
competitive landscape, and a page for the individual assignments. All of the
content - stage status, reports, prototype downloads and member assignments -
is driven by the files in `src/data/`, so the pages update as the project moves.

## Run it locally

```bash
npm install
npm run dev
```

Open the URL Vite prints (usually `http://localhost:5173`).

| Script            | What it does                                    |
| ----------------- | ----------------------------------------------- |
| `npm run dev`     | Start the Vite dev server with hot reload       |
| `npm run build`   | Build the production site into `dist/`          |
| `npm run preview` | Serve the built site locally                    |
| `npm run deploy`  | Build and push `dist/` to the `gh-pages` branch |

## Project structure

```bash
src/
  components/
    Header.jsx         green header; nav links, collapses to a menu button on mobile
    Footer.jsx         green footer; project links, all six stages, status, repository
    Layout.jsx         page shell + skip link + scroll-to-top on navigation
    Logo.jsx           renders assets/logo.png
    Icons.jsx          inline icon set (no icon library)
    PhoneMockup.jsx    decorative app screen mock-up (currently not rendered)
    StageTimeline.jsx  the six stages as cards linking to their pages
  assets/
    logo.png           project logo (header, hero, footer, favicon)
  utils/
    scroll.js          scrolls to a section by id (the hash router owns the URL hash)
  pages/
    Home.jsx           hero, stage progress, product goals, assignment progress
    Project.jsx        problem, users, goals, competitors, features, principles
    Stages.jsx         all six stages as cards
    Stage.jsx          one dynamic stage page (objectives, deliverables, builds, report)
    Assignments.jsx    per-member assignments and report links
    NotFound.jsx       404 page
  data/
    site.js        project name, tagline, one-liner - rebrand here
    product.js     problem, target users and roles, goals, features, principles
    landscape.js   competing apps + how we differ
    stages.js      content for the 6 stages - edit this to update stage pages
    members.js     one entry per group member (name, number, assignments + report link)
  index.css      all styling (paper background, tokens at the top)
```

To change the name, stage content, product brief, competitors or assignments,
you only need to edit the files in `src/data/` - the pages are generated from
that data.

## Routes

| Route             | Page                                                                                  |
| ----------------- | ------------------------------------------------------------------------------------- |
| `/`               | Overview: hero, the six stage cards with progress, product goals, assignment progress |
| `/project`        | The product: problem, target users, goal, competitive analysis, features, principles  |
| `/stages`         | All six stages as cards, straight to each stage page                                  |
| `/stages/:slug`   | One page per stage: objectives, deliverables, build links, report                     |
| `/assignments`    | Individual assignments per group member, each with its own report                     |
| anything else     | 404 page with a link back home                                                        |

The competitive landscape used to be its own page. It is now a section on
`/project`, so everything about the product lives in one place.

## Updating the content

Everything lives in `src/data/`:

- **Stage status** - each stage in `src/data/stages.js` has a `status` of
  `upcoming`, `active` or `done`. The home page, footer and stage cards all read
  it, so progress is never hard-coded.
- **Stage reports** - the `report` field holds the Google Drive URL of that
  stage's report. Set it to `null` and the page shows a "being finalized" note
  instead.
- **Prototype downloads** - a stage can also have a `builds` array of
  `{ label, url }` entries. Stage 4 uses this for the standalone Android `.apk`
  and the source-code `.zip`; the buttons appear above the report link.
- **Assignments** - `src/data/members.js` holds one entry per group member, with
  each assignment's title, description, due date, status (`tba`, `open`,
  `in-progress`, `done`) and its own report link.

## Deploying to GitHub Pages

**Option A - GitHub Actions (recommended, already set up):**

1. Push this project to a GitHub repository.
2. In the repo, go to **Settings &rarr; Pages** and set **Source** to
   **GitHub Actions**.
3. Push to `main`. The included workflow
   (`.github/workflows/deploy.yml`) builds the site and deploys it
   automatically. Your site will be live at
   `https://<username>.github.io/<repo-name>/`.

**Option B - manual deploy with `gh-pages`:**

```bash
npm install
npm run deploy
```

This builds the site and pushes `dist/` to a `gh-pages` branch. Then in
**Settings &rarr; Pages**, set **Source** to the `gh-pages` branch.

> The site uses a hash-based router (`/#/project`, `/#/stages/...`) and a
> relative Vite `base`, so it works out of the box under any repo name with no
> extra configuration on GitHub Pages.

## Design notes

- **Paper, not white**: the page is a light neutral (`#F4F2EC`) with white cards,
  the header and footer are forest green (`#0E3B2A`), and orange (`#DC4E12`) is
  reserved for emphasis - orange used as text or as a button fill takes the
  darker step (`#B03C0B`). Sections are separated by hairline rules and
  whitespace, not by background colour. Every text pair clears WCAG AA: white on
  green 12.5:1, muted white on green 7.6:1, orange on paper 5.4:1, body grey on
  paper 5.6:1.
- **Typography** is a single family, `Inter`, with `JetBrains Mono` for the small
  labels and the stage numbers. Weight 600 and tight tracking instead of heavy
  uppercase display type.
- **The header has four links** (Home, The product, Stages, Assignments). Below
  760px they collapse behind a menu button that toggles the same nav; there is
  no dropdown anywhere. The footer lists all six stages, the repository link and
  the current completion status.
- **The six stages are cards** in a three-column grid on the home page and on
  `/stages`, each one a single link to its own page. No tabs, no carousel.
- **Stage pages are data-driven**: status and dates, objectives, deliverables,
  optional build downloads, the report link (or a "being finalized" note), and
  previous/next stage navigation.
- **Assignments are individual**, so the assignments page lists each group
  member with their own assignment cards and progress bar. Every card carries
  its own report link (a Google Drive URL, or "not published yet") - edit
  `src/data/members.js`.
- **The hero shows the project logo** on the green block. `PhoneMockup.jsx`
  still contains a decorative HTML/CSS app screen and is marked `aria-hidden`,
  but it is not currently rendered.
- **Motion is minimal**: short colour transitions on hover and focus only, no
  keyframes, and everything collapses under `prefers-reduced-motion`.

## Tech

- [React](https://react.dev/) + [Vite](https://vitejs.dev/)
- [react-router-dom](https://reactrouter.com/) (`HashRouter`)
- Plain CSS, no UI framework
