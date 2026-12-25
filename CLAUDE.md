# WalletLanding

Marketing landing page. Vite + React + Tailwind, prerendered to static HTML,
in ten languages.

## Commands

| Command             | What it does                                                        |
| ------------------- | ------------------------------------------------------------------- |
| `npm run dev`       | Vite dev server (plain SPA, no prerender; `/fa/` etc. work)         |
| `npm run serve`     | `scripts/serve.mjs` — static `dist/` server on 127.0.0.1:4100       |
| `npm run qa:visual` | Playwright + axe over a running server (see README)                 |
| `npm run icons`     | Re-render the platform icons in `public/` from `favicon.png`        |
| `npm run service:*` | systemd unit `wallet-landing`, running `serve.mjs` behind nginx     |
| `npm run check`     | typecheck + lint + format:check — run this before calling work done |

## Stack

- **Vite 8** + **React 19**, TypeScript, project-references tsconfig
  (`tsconfig.app.json` for `src/`, `tsconfig.node.json` for `vite.config.ts`
  plus `src/i18n/locales.ts`, which the config imports).
- **Tailwind CSS v4** via `@tailwindcss/vite`. There is no `tailwind.config.js` —
  v4 is CSS-first, so design tokens are declared in the `@theme` block of
  `src/index.css`. Adding `--color-foo` there is what makes `text-foo`,
  `bg-foo`, `border-foo` exist. Unused tokens are tree-shaken out of the build.
- **oxlint** + **oxfmt** (Oxc). oxfmt also sorts imports and Tailwind class
  lists, so don't hand-order either — run `npm run format`.
- **vite-react-ssg** in single-page mode, rendering one page per language
  (see "Languages"). No router.

## Prerendering — the part that is easy to break

The whole point of the SSG setup is that crawlers which don't execute
JavaScript still receive the full page. Google renders JS; GPTBot,
PerplexityBot and ClaudeBot largely do not. Verify with:

```sh
npm run build && grep -c "<h1" dist/index.html dist/fa/index.html   # each must be >= 1
```

Rules that follow from this:

- **Import from `vite-react-ssg/single-page`, never from `vite-react-ssg`.**
  The root entry pulls in `react-router-dom` at runtime, which is not installed.
- **No browser globals at module top level.** `window`, `document` and
  `localStorage` do not exist during the render pass. Put such access inside
  `useEffect`, or wrap the component in `<ClientOnly>` from
  `vite-react-ssg/single-page`. The one deliberate exception is the
  `typeof window` guard in `src/main.tsx` that picks the locale on the client.
- **Content that must be indexed cannot be behind an effect or a fetch.** If it
  isn't in the first render, it isn't in `dist/<lang>/index.html`.
- **Don't put `<title>` or `<meta name="description">` in `index.html`.** The
  injector prepends helmet output to `<head>` without removing what's already
  there, so you would ship two of each.
- **Never write the text `<html` in `index.html` before the root element, not
  even in a comment.** The injector adds `lang`/`dir` by replacing the first
  `<html` it finds. That is also why the root element carries no attributes:
  each page sets its own through `<Head>` in `Seo.tsx`.
- **`<Head>` serializes title, meta, link, script and `<html>`/`<body>`
  attributes — nothing else.** A `<style>` inside `<Head>` is silently dropped
  from the prerender.
- **beasties (critical CSS) cannot see attributes on `<html>` and skips
  `:lang()` selectors outright.** Anything that must be in the inlined
  first-paint CSS and varies per page has to key off `body[data-script=…]`,
  which is why that attribute exists. Bare `html {}` and `:root {}` are kept.
- **The full stylesheet does not block the first paint**, so that inlined CSS is
  all a slow connection sees at first. `vite-react-ssg` still asks for beasties
  0.1; the `overrides` entry in `package.json` is what gives it the newer one.

## Languages

`/` is English; every other language lives at `/<code>/` — fa, ar, es, pt, hi,
zh, ru, fr, tr. Switching language is a real navigation; nothing on the client
decides what language a page renders in — the URL already did.

- **The list** is `src/i18n/locales.ts`: code, BCP 47 tag (what `<html lang>`
  and `hreflang` get — Chinese is `zh-Hans`), endonym, direction, `og:locale`,
  writing system, and the extra Google Fonts family the script needs. It is
  imported by `vite.config.ts` too (routes and sitemap), so it must stay free
  of browser and Vite globals.
- **Copy** is one file per language in `src/i18n/`, each typed as `Content`
  (`types.ts`), so a string missing from any language fails `tsc`. `en.ts` is
  the reference. The other nine were translated from it by Claude and have not
  been reviewed by native speakers — `TODO(content)` before launch.
- **How the build gets its pages.** `includedRoutes` in `src/main.tsx` returns
  `allRoutes()` from `src/route.ts` — one path per locale, plus the blog;
  vite-react-ssg calls `createRoot(false, path)` per route and the callback
  swaps `ctx.app` for the page that path names (`routePath` is in the context).
  In the browser the same `routeFromPath` reads it off `location.pathname`.
  There is still no router: `src/route.ts` is only an agreement about what the
  paths are, and every link between pages is a real navigation.
- **Adding a language:** add it to `locales.ts`, write `src/i18n/<code>.ts`,
  register it in `src/i18n/index.ts`. If its script isn't Latin, Cyrillic,
  Arabic, Devanagari or Han, add a `body[data-script='…']` block in
  `index.css`. Build and check `dist/<code>/index.html`.
- **Head, per page:** title/description, canonical to the locale's own URL,
  `hreflang` links for all ten plus `x-default`, `og:locale` and alternates,
  JSON-LD `inLanguage`. The generated sitemap carries the same alternates.
- **RTL (fa, ar).** Use logical Tailwind utilities — `ps-`/`pe-`, `ms-`/`me-`,
  `start-`/`end-` — never `pl-`/`pr-`/`ml-`/`mr-`, and logical properties in
  CSS. Flex and grid mirror on their own. The 3D scene is deliberately _not_
  mirrored (it is a picture); the balance on it is `dir="ltr"` because a number
  with a unit is data.
- **Fonts.** Archivo + IBM Plex Mono cover Latin, Turkish included. Other
  scripts add one family per page from `<Seo>` — Vazirmatn (fa, ar), Noto Sans
  Devanagari (hi), Noto Sans SC (zh), Golos Text (ru) — placed _after_ Archivo
  in the stack, so brand words and Latin terms stay in Archivo and only that
  script's glyphs fall through. The English page never loads them.
- **Per-script typography** is a handful of custom properties
  (`--tracking-display`, `--tracking-eyebrow`, `--tracking-label`,
  `--leading-display`) set on `body[data-script]` in `index.css`: Arabic script
  gets zero tracking everywhere (letters connect), Devanagari and Han get no
  negative tracking, all three get taller display leading, and
  `font-size-adjust` is switched off for them.
- **The switcher** (`LanguageMenu.tsx`) is a `<details>` with plain links, so
  it is in the static HTML and works with JavaScript off; JS only adds light
  dismiss. It is not a popover because anchor positioning is not reliably
  available and a top-layer popover cannot otherwise be anchored to the header.
  The footer repeats the links for crawlers. Each language shows a flag,
  drawn with `<use>` from the SVG sprite in `Flags.tsx` so the ten symbols
  ship once per page inside the static HTML; the language-to-flag mapping is
  `flag` in `locales.ts` (a convention - a language is not a country).
- **First visit picks the language.** A small script in `<head>` reads
  `navigator.languages` and replaces `/` with that language's page. English
  wins the moment it appears in the list, and an unrecognised language stays on
  English, so the fallback is to do nothing at all. It is generated from
  `locales.ts` by `plugins/locale-redirect.ts` and written into `index.html` in
  place of the `<!--locale-redirect-->` comment, so adding a language still
  needs no edit here.
  - **Only on `/`.** Every language has a home page, so the target always
    exists; a deep link is already a deliberate page in a deliberate language,
    and being moved off it would lose the page you asked for.
  - **Only once.** The key is `nura.locale` in `localStorage`, written both by
    that script and by the switcher through `src/i18n/preference.ts` — so a
    reader who picks English while their browser is Persian keeps English, and
    nobody is ever redirected twice. That key is the only client-side language
    state on the site, and it decides nothing about what a page renders.
  - **Inline, synchronous, above the font stylesheet.** The React entry is a
    module script and so runs after first paint, which would show a sentence of
    English before yanking it away; and a sync script placed after a stylesheet
    waits for that stylesheet to load.

## Blog

Markdown files, no admin panel, no database, in all ten languages:
`/blog/` and `/blog/<slug>/` in English, `/<lang>/blog/…` elsewhere.

- **Content** is `src/content/blog/<slug>/<lang>.md`. The directory _is_ the
  index — adding a file adds a page, in the build and in the sitemap. The slug
  is shared across languages (it stays English) so translations pair up.
- **Frontmatter** is `title`, `description`, `date` (`YYYY-MM-DD`) and `tags`
  (comma-separated). A missing field fails the build rather than shipping an
  untitled post.
- **A post exists in a language only if that file exists.** That is what
  decides hreflang, the sitemap alternates and the switcher: an untranslated
  post is absent in that language, never served as English under a Persian
  URL. `src/blog/posts.ts` is where that rule lives.
- **Markdown is compiled at build time** by `plugins/markdown.ts` into
  `export const meta` / `export const html`. The dialect is small on purpose —
  headings, paragraphs, lists, quotes, fenced code, rules, and inline
  code/bold/italic/links. Note oxfmt formats the posts too and rewrites
  `*this*` into `_this_`, so the renderer accepts both.
- **Post bodies are not in the browser bundle.** `posts.ts` globs `html` only
  when `import.meta.env.SSR || import.meta.env.DEV`, so the production client
  build tree-shakes every body out; `PostBody.tsx` reads the markup back off
  the prerendered DOM, which also keeps hydration a no-op. Adding fifty posts
  therefore adds no post text to the landing page. If you make the body reach
  React some other way, check `dist/assets/*.js` for a sentence from a post.
  The frontmatter is the exception: `meta` is eager, so every post's title,
  description and tags, in every language, are in the one bundle every page
  loads - about 330 bytes a file, which at 350 files is over a third of it.
- **Reading time** is counted at build time — words, or Han ideographs where
  there are no spaces.
- **Dates stay ISO** in the mono face. They are data, and a `<time dateTime>`
  is also what a crawler wants; per-locale month names would risk a hydration
  mismatch between Node's ICU and the browser's.
- **`.prose` in `index.css`** is the only running text on the site, so it is
  the one place with typographic defaults instead of utilities. All logical
  properties, so RTL mirrors for free. Links there are underlined ink, never
  the seal blue.
- **Two kinds of post.** The explainers are evergreen and name nobody. The
  posts tagged `news` are pegged to a dated event about a named company, and
  the rules for those are stricter: every figure is attributed in the sentence
  to the source it came from, the `date` is the day the post was actually
  published (never the day of the event), and the post ends with a `Sources`
  list - the only external links on the blog. Where trackers disagree, say so
  rather than pick one. The paragraph about Nura in them is held to the same
  README-only rule as the landing page: it never says Nura detects, blocks or
  would have prevented anything.
- **Links between posts are written per language** (`/fa/blog/<slug>/`), as on
  the text pages; the markdown does not know which locale it is in.
- **The index order is date, then slug** (`byNewest` in `posts.ts`). Posts
  published on one day tie on the date, and a comparator that leaves a tie
  open is sorted differently by Node and by the reader's browser - a hydration
  mismatch on the index.
- **A frontmatter value must not start or end with a quotation mark.** The
  parser strips one from each end, so a title that opens with a quoted word
  loses the quote.

## Text pages

Privacy policy, terms of use and support, at `/<slug>/` and `/<lang>/<slug>/`
(`privacy`, `terms`, `support`). Same pipeline as the blog, separate directory:

- **Content** is `src/content/pages/<slug>/<lang>.md`, read by `src/pages.ts`
  and rendered by `TextPage.tsx`. Frontmatter as for posts; `date` is shown as
  "Last updated" and is the sitemap `lastmod`, so bump it when the text changes.
  The same file-exists rule decides which languages a page is in.
- **The footer** links them in every language, labelled with each page's own
  `title`. Links between them are written per language (`/fa/privacy/`), since
  the markdown has no idea which locale it is in.
- **No external links, no contact details.** The owner wants these pages about
  the app only: third-party services the app contacts are named as categories,
  and "contact us" points at the community links in the footer.

## SEO

- `public/og.png` (1200x630) is the social card. It is a rendered screenshot,
  not a hand-drawn asset: the source page is `design/og.html`, opened at
  1200x630 and captured. Re-render it if the headline or the platform list
  changes, since it repeats them as text.
- **The platform icons are rendered too.** `public/favicon.png` (512px, full
  bleed, opaque) is the master, scaled down from the Wallet repository's
  `src-tauri/icons/ios/AppIcon-512@2x.png`; `npm run icons`
  (`scripts/icons.mjs`) renders `favicon.ico` (16/32/48), `apple-touch-icon.png`
  (180), `icon-192.png`, `icon-maskable-512.png` and `mark.png` (the header
  logo, also on the social card) from it, and all of them are checked in. Re-run
  it when the master changes rather than editing an output, then re-render
  `og.png`. The `.ico` and `mark.png` are drawn at 150%, because the mark at 53%
  of a 16px tab is eight pixels; the maskable one at 115%, which still fits the
  centred circle, 80% of the icon wide, that is all Android promises to show.
  Nothing is drawn below 100%: the ground is not a flat colour, so padding it
  would show as a seam.
- `src/site.config.ts` holds what is the same in every language: brand name,
  canonical origin, icon, social image, repository, platform list. Title and
  description are per language, in the content files. `Seo.tsx` turns both
  into head tags (Open Graph, Twitter card, canonical, hreflang, JSON-LD
  `Organization` + `SoftwareApplication` + `WebSite` + `WebPage`). The first
  three describe the site, are byte-identical on all ten pages and point `url`
  at the site root; only `WebPage` is per-page, and it is what carries this
  URL's language, title and image. Keeping per-page facts off the shared `@id`s
  is what stops the ten pages from merging into one contradictory entity.
- **The domain is baked in at build time.** Every absolute URL — canonical,
  hreflang, Open Graph, JSON-LD, and the `robots.txt` / `sitemap.xml` that
  `vite.config.ts` emits — is written with `ORIGIN_PLACEHOLDER` from
  `src/site.config.ts`, which is `https://nurawallet.app`. The name is left
  over from when it held `https://origin.invalid` and nginx rewrote it on the
  way out with `sub_filter`. Nothing rewrites it now, under nginx or in the
  Docker image; an nginx rule for it that is still in place finds nothing to
  replace.
  - Serving the site on another host works, but its canonicals and sitemap
    still name `nurawallet.app`. Moving to a new domain means changing that
    constant and rebuilding.
  - In the browser `absoluteUrl` resolves the origin from `location` instead,
    read off `globalThis` because `vite.config.ts` type-checks this file without
    the DOM lib. So JavaScript clients see the host actually serving the page;
    crawlers that never run it get the baked one.
  - `vite.config.ts` imports `src/site.config.ts`, so keep that file free of
    Vite and browser globals at the top level, the way `locales.ts` is.
  - `robots.txt` and `sitemap.xml` are generated, not checked in; don't add
    copies to `public/`.
- The blog adds `Blog`, `BlogPosting` and `BreadcrumbList` nodes
  (`src/blog/schema.ts`), appended to that same graph through `<Seo graph>`.
  A post page is `og:type=article` and carries `article:published_time`.
- `sitemapEntries` in `vite.config.ts` reads the locale list _and_ the content
  directory with `node:fs`, so blog URLs carry their own `lastmod` (the post's
  date) and only the alternates that exist. The app reads the same directory
  through `import.meta.glob`: one source of truth on disk, two readers.
- `robots.txt` names the AI crawlers explicitly. `Allow: /` under `*` already
  covers them, but `Google-Extended` and `Applebot-Extended` are AI-training
  opt-outs where being named is what makes the intent unambiguous.
  - **Cloudflare can overrule it.** With its managed robots.txt on, it puts its
    own `Disallow` groups for those same crawlers above ours, and its AI bot
    blocking answers them 403 before the request reaches the server. Both are
    dashboard settings, so check the live file, not only `dist/robots.txt`.
- **The web app manifest is per language and generated**, like robots.txt and
  the sitemap: `vite.config.ts` emits `/manifest.webmanifest` and
  `/<lang>/manifest.webmanifest` from the locale list, and `Seo.tsx` links the
  one belonging to the page's language (a blog post links its language's, not
  its own path). `id` and `scope` are `/` in all ten, so the ten files are one
  site in ten languages rather than ten apps - the same split the JSON-LD graph
  makes; only `lang`, `dir` and `start_url` differ.
  - **Every URL in it is root-relative**, so the origin never comes up.
    Manifest URLs resolve against the manifest itself, so going relative costs
    nothing and keeps the ten files right on whatever host serves them.
  - **`display` is `browser`, deliberately.** This site is the datasheet for a
    native wallet, not the wallet; an installed standalone window carrying the
    app's icon and name while being a marketing page is the confusion a
    self-custody product must not create. Change it to `standalone` only if
    making the page itself installable is actually wanted.
  - The icon links (`icon`, `apple-touch-icon`) stay in `index.html`: they are
    the same in every language. The manifest lists 192 and 512 as `any` and the
    maskable file as its own `maskable` entry - never `any maskable` on one
    file, which gets the full-bleed artwork cropped by the launcher.
    `theme_color` comes from `siteConfig.themeColor`,
    which `index.html`'s `<meta name="theme-color">` and `--color-paper` in
    `index.css` repeat - keep the three in step.

## Docker

`Dockerfile` builds the site and runs `scripts/serve.mjs` on it, for hosts that
deploy from the repository (Coolify) rather than from a checkout with the
systemd unit. Two stages: the build one has the toolchain, the one that runs
has only `dist/` and `serve.mjs`.

- **The container listens on `0.0.0.0:4100`**, set by `HOST` and `PORT` in the
  image, because `serve.mjs` defaults to loopback and nothing outside a
  container can reach that. The healthcheck reads `PORT` too, so overriding it
  moves both.
- **The pages name `https://nurawallet.app`** (see "SEO"), so that is the
  domain to give the host. TLS and compression belong to the host's proxy, as
  they do to nginx elsewhere.
- **The build fails if `dist/index.html` or `dist/fa/index.html` has no
  `<h1>`** - the prerender check from above, as a gate.
- **The healthcheck is `node`**, because the slim image has neither `curl` nor
  `wget`; a check configured in the host's dashboard would need one of them.

## Design system

Direction: **a datasheet for a sealed instrument, in black, one blue and white.**
The page is a blue-black ground with paper-white ink, and that blue held back for
one job — not the violet-gradient-and-glass-card crypto default. The colours came
from the previous app icon. The current one (`public/favicon.png`) is a
cyan-to-blue gradient on navy, and the palette deliberately did not follow it: a
gradient has no single blue to reserve.

- **Colour.** `--color-paper` (`#070b12`) and `--color-ink` carry the page.
  `--color-seal` is the one blue (`#22b8f5`) and is reserved for exactly one
  idea: the boundary your key does not cross. It appears on the hero ring, the
  sealed chip, the "never leaves the device" markers and the divider in the
  boundary section — nowhere else, not even the language menu's current mark.
  The primary button is white on purpose; making it blue would dilute the one
  signal the page depends on. `--color-seal-ink` is the same hue lifted for
  small text; both clear 4.5:1 on the ground. The device slab is a step lighter
  than the ground and separates from it by a hairline ring and top highlight,
  since a dark shadow on a dark page shows nothing. The flags in the language
  menu are the one place other colours appear; they are small and ringed by
  a hairline so they read as data, not decoration.
- **Type.** Archivo (`--font-display`, weight 800, `font-stretch: 112%`, tight
  negative tracking) against IBM Plex Mono. The mono is not decoration: it is
  reserved for things that are literally data or labels — addresses, balances,
  ciphertext, eyebrows, buttons. Non-Latin scripts: see "Languages".
- **Structure.** Sections use `<Section>`, which is the datasheet grid — mono
  label in a start-side rail, content in the main column, hairline rule between
  sections. Numbering (01/02/03) appears only in the seal section, because that
  is the one place the order is real information. The builds section is rows,
  not cards: six platforms, one hairline each, a monochrome platform mark
  (`PlatformIcon.tsx`) at the start of the row and the links at the end. A
  platform with no build says so in the link's place.

### The hero scene

`Hero` and `DeviceScene` share one `transform-style: preserve-3d` stage. The
headline sits on its own Z plane in front of the device layers, so the type and
the object parallax against each other as the pointer moves — that is the
signature, and it is why the copy is inside the scene rather than beside it.

Depth order, back to front: measurement grid → ciphertext vault → seal boundary
ring → the slab (with extruded bottom and right faces) → the sealed chip.

Deliberate choices worth keeping:

- **CSS 3D, not WebGL.** Three.js would add ~160 kB gzip to the LCP path and
  would not prerender. The scene costs nothing and ships inside the static HTML.
- **`.device-box` carries a resting `rotateX(6deg) rotateY(-17deg)`.** Without
  it the planes stack into flat rectangles, and the depth would only ever appear
  on hover — which never happens on touch. It is not flipped for RTL.
- **`usePointerTilt` bails out on coarse pointers and reduced motion.** The
  scene is composed to look finished at rest.
- **`CIPHERTEXT` and the figures are fixed.** Anything generated at render time
  would differ between the prerender and hydration.
- The scene is `aria-hidden` — it pictures claims that are stated as text below,
  and the balance and address on it are illustrative.

## Open TODOs

Search the tree for `TODO(content)`, `TODO(design)` and `TODO(deploy)`:

- `TODO(content)` — in `src/i18n/en.ts`, the "goes to the network" list is
  reasoned from the README rather than read off the implementation. The page
  lists five platforms (Windows, macOS, Linux, Android, iOS) at the owner's
  request; the latest release ships three (Windows, Linux, Android), iOS is on
  the App Store, and the README names only Windows and Android — reconcile them.
  The nine translations need a native-speaker pass — the interface copy in
  `src/i18n/` and the nine translated posts under `src/content/blog/` alike.
  `twitterHandle` in `src/site.config.ts` is still null.
  The text pages under `src/content/pages/` have no contact email and no
  private channel for reporting a vulnerability. The terms of use were drafted
  by Claude and need a legal review; all nine translations of the three pages
  need a native-speaker pass.
- `TODO(deploy)` — Windows, Linux and Android download their asset straight
  from `/releases/latest/download/<file>`, so they follow the newest release on
  their own as long as the asset file names don't change; Android also links to
  Google Play. iOS is installed only from the App Store, so it has a `store` and
  no `href`. macOS has neither in `siteConfig.platforms`, so its row says there
  is no build; set its `href` once one exists.

Every product claim on the page traces to the Nura Wallet README. Do not add
security claims beyond it — this is the page people use to decide whether to
trust the app with their keys.
