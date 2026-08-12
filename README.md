# Selector Dojo — XPath & CSS practice

A self-contained, browser-based training ground for writing XPath and CSS selectors. It presents a realistic "QA Console" mock page and 15 progressively harder challenges (grouped into 5 ranks) that ask you to locate specific elements, with live match highlighting, hints, and worked explanations.

## Features

- **15 challenges across 5 ranks** — from basic tag/id selection up to computed column positions, axis traversal (`ancestor`, `following`, `preceding-sibling`), and CSS vs. XPath tradeoffs.
- **Live feedback** — matches are highlighted on the mock page as you type, with a running match count and error messages for invalid selectors.
- **XPath and CSS modes** — some challenges lock you into one language, others let you solve the same problem both ways.
- **Hints, constraints, and "show answer"** — each challenge can forbid or require certain selector constructs (e.g. "no `@id`", "must use `following-sibling`") to force a specific technique.
- **Teaching notes** — every solved or revealed challenge shows a "why it works" explanation plus the equivalent XPath/CSS pair.
- **Axis cheat sheet** — a reference table of XPath steps/axes and their closest CSS equivalents.
- **Progress persistence** — solved/revealed state is saved automatically (via a `window.storage` API if present) and can be reset at any time.

## Getting started

### Run directly

The app is a single static `index.html` with inline CSS/JS and no runtime dependencies — just open `index.html` in a browser.

### Run via the dev server

```bash
npm install
npm start
```

This launches `webpack serve` (via `webpack.config.dev.js`) and opens the app in your default browser.

### Build for production

```bash
npm run build
```

Bundles the app into `dist/` using `webpack.config.prod.js`.

## Project structure

```
index.html              Full app: markup, styles, challenge data, and logic
js/app.js                Webpack entry point
css/style.css             Stylesheet (referenced by the build)
webpack.common.js         Shared webpack config
webpack.config.dev.js     Dev server config
webpack.config.prod.js    Production build config
404.html                  Fallback page
favicon.ico, icon.png/svg, site.webmanifest   App icons/metadata
```

## How it works

The mock "QA Console" page (a test run summary with filters, a results table, and a defects panel) is parsed into an isolated `DOMParser` document so that `//` XPath expressions and CSS selectors query only the mock page, not the trainer UI itself. Each challenge defines:

- an `expect` CSS selector describing the target node(s),
- optional `require`/`forbid` regex constraints on the selector text you type,
- hints, a solution, and a teaching note.

Submitted selectors are evaluated against the mock document and compared node-for-node against the target set to determine correctness.
