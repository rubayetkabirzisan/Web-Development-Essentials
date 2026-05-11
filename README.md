# Web Development Essentials

A structured, hands-on collection of **60+ daily exercises** built while completing a full web development curriculum — covering HTML, CSS, and JavaScript from the ground up. Each `Day` folder maps to a specific lesson and contains working, self-contained code you can open directly in a browser with no build tools or setup required.

The repo follows a deliberate learning path: concepts are introduced incrementally, demonstrated in isolation, and then applied together in progressively larger projects. By the end, you will find real-world page clones (Netflix India, UltraEdit), a JavaScript mini-game (Faulty Calculator), and a complete multi-section layout built entirely with HTML and CSS.

---

## Table of Contents

- [HTML — Building the Structure](#html--building-the-structure)
- [CSS — Styling and Layout](#css--styling-and-layout)
- [JavaScript — Bringing Pages to Life](#javascript--bringing-pages-to-life)
- [Getting Started](#getting-started)
- [Repository Structure](#repository-structure)
- [Concepts Reference](#concepts-reference)
- [Notes](#notes)

---

## HTML — Building the Structure

The HTML section covers the foundational building blocks of the web: how browsers interpret markup, how elements relate to each other, and how to use the right tag for the right job.

**`Day 1` — First HTML Page**
The starting point: a well-formed `<!DOCTYPE html>` document with `<html>`, `<head>`, and `<body>`. Covers what a browser actually renders and why proper document structure matters from the very first file you write.

**`Day 2` — First Working Webpage**
A three-file setup (`index.html`, `style.css`, `script.js`) that introduces how HTML, CSS, and JavaScript operate as separate concerns, all linked to a single page. The foundation of every web project.

**`Day 3` — Page Titles and Structure**
Explores the `<title>` tag, heading hierarchy (`h1`–`h6`), and paragraphs. Introduces the idea that HTML tags carry semantic meaning beyond just visual formatting.

**`Day 4` — Bookmark Manager Mini-Project**
An early applied exercise using headings, paragraphs, and inline styles to build a simple bookmark page. Includes a dedicated `bookmarkmanager.html` alongside `index.html`, showing how a multi-page site links between documents.

**`Day 5` — Images in HTML**
Covers the `<img>` tag, `src` and `alt` attributes, relative vs absolute paths, and the practical difference between raster (`.jpg`) and vector (`.svg`) image formats. Both formats are demonstrated side by side.

**`Day 6` — About Page Layout**
An early structural exercise using headings, paragraphs, and anchor links to build a basic "About" page — the typical starting point for any personal portfolio or developer profile.

**`Day 7` — HTML Forms**
Introduction to interactive HTML: `<form>`, `<input>` types (`text`, `email`, `password`, `radio`, `checkbox`), `<select>`, `<textarea>`, and `<button>`. Covers key attributes including `name`, `placeholder`, `required`, and `action`.

**`Day 8` — Inline vs Block Elements**
A concept-heavy lesson accompanied by a comprehensive reference file (`ComprehensiveText.txt`) cataloguing every major HTML block and inline element with descriptions. Demonstrates how `<div>` and `<span>` behave differently in layout and when to reach for each.

**`Day 9` — IDs and Classes**
Covers the `id` and `class` attributes, how they're used to target elements precisely in CSS and JavaScript, and the critical rule that `id` must be unique per page while `class` is freely reusable.

**`Day 10` — Multimedia: Audio, Video, and SVG**
Embeds a local `.mp3` audio file and `.mp4` video using the `<audio>` and `<video>` elements, with `controls`, `autoplay`, `loop`, and `muted` attributes demonstrated. Also introduces inline SVG as a resolution-independent image format.

**`Day 11` — Semantic HTML**
Introduces the full set of semantic structural tags — `<header>`, `<footer>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>` — alongside a visual reference image (`semantic-tags.png`). Covers why semantic HTML is foundational for accessibility, screen readers, and SEO.

**`Day 13` — HTML Tables**
Builds tables from scratch using `<table>`, `<thead>`, `<tbody>`, `<tr>`, `<th>`, and `<td>`. Demonstrates `colspan` and `rowspan` for spanning multiple columns or rows, and discusses when tables are the right tool vs when CSS layout should be used instead.

**`Day 14` — More HTML Elements**
Explores lesser-used but practically important tags: `<abbr>`, `<blockquote>`, `<code>`, `<pre>`, `<kbd>`, `<mark>`, `<details>`, and `<summary>`. Useful for documentation-style pages and developer-facing content.

---

## CSS — Styling and Layout

The CSS section is the largest part of the repo, progressing from basic color and typography through complex Flexbox and Grid layouts, responsive design, animations, and real UI component builds.

**`Day 15` / `Day 16` — Introduction to CSS**
Covers the three ways to apply CSS (inline, internal stylesheet, external file), the `<link>` tag, rule syntax (selector → declaration block), and foundational properties: `color`, `background-color`, `font-size`, and `font-family`.

**`Day 17` — CSS Selectors**
A thorough walkthrough of every major selector type: element, class (`.`), ID (`#`), universal (`*`), attribute selectors, pseudo-classes (`:hover`, `:first-child`, `:nth-child`), pseudo-elements (`::before`, `::after`), and combinators (descendant, child `>`, adjacent sibling `+`, general sibling `~`).

**`Day 18` — The CSS Box Model**
Demonstrates `margin`, `border`, `padding`, and `content` as the four layers surrounding every element. Covers `box-sizing: border-box` and explains concretely how it changes width and height calculations — a common source of layout bugs.

**`Day 19` — Colors in CSS**
A dedicated exploration of the CSS color system: named colors, hex codes (`#rrggbb`, `#rgb`), `rgb()`, `rgba()`, `hsl()`, and `hsla()`. Includes a companion `colors.html` demo file to compare all formats visually side by side.

**`Day 20` — CSS Specificity and the Cascade (Part 1)**
Introduces how the browser decides which CSS rule wins when multiple rules compete for the same element. Covers specificity weight (inline styles > IDs > classes > elements), source order, and the inheritance model.

**`Day 21` — CSS Specificity and the Cascade (Part 2)**
Deepens the specificity topic with compound selectors, the `!important` declaration, and practical strategies for keeping specificity manageable in larger stylesheets.

**`Day 22` — Advanced Selectors and Combinators**
Builds on earlier selector knowledge with real-world patterns: chaining multiple classes, combining pseudo-classes, and using combinators to target precise positions in the DOM without adding extra markup.

**`Day 23` — The Display Property**
Explores `display: block`, `inline`, `inline-block`, `none`, and previews `flex` and `grid`. Shows how switching the display value fundamentally changes how an element participates in layout — the single most impactful CSS property to understand early.

**`Day 24`–`Day 27` — Core CSS Properties**
Four lessons covering the properties used in almost every project: text properties (`text-align`, `text-decoration`, `letter-spacing`, `line-height`), CSS units (`px`, `em`, `rem`, `vw`, `vh`, `%`), background images (`background-image`, `background-size`, `background-repeat`, `background-position`), and list styling.

**`Day 28` — CSS Position**
A detailed walkthrough of all five position values: `static`, `relative`, `absolute`, `fixed`, and `sticky`. Demonstrates how `top`, `right`, `bottom`, `left`, and `z-index` interact, and explains how `absolute` elements locate their nearest positioned ancestor. Includes inline notes on how `transform`, `filter`, and `perspective` can also silently create a new positioning context — a subtle bug that trips up experienced developers.

**`Day 30` — CSS Variables (Custom Properties)**
Declares reusable CSS variables in `:root` and consumes them with `var()`. Demonstrates scoped variable overrides on individual child elements, fallback values syntax, and how a handful of variables can theme an entire page by changing one declaration.

**`Day 31` — Media Queries and Responsive Design**
Introduces `@media` rules with `screen`, `max-width`, `min-width`, and `orientation`. Demonstrates a layout that switches from `flex-direction: row` to `column` at a defined breakpoint — the core pattern behind every responsive website.

**`Day 32` — CSS Card Component**
A practical UI exercise: three identical content cards built with Flexbox, rounded corners, Google Fonts (`Poppins`, `Baloo Bhai 2`), tag capsule labels (pill-shaped `<span>` elements using `border-radius`), and a hover-interactive button. Demonstrates how multiple CSS properties combine to produce a polished, reusable component.

**`Day 34` — Float and Clear**
Covers `float: left/right`, the `clear` property, and the float collapse problem where a floated container loses height. Introduces the clearfix pattern and explains why Flexbox and Grid have replaced floats for layout — while floats remain relevant for wrapping text around inline images.

**`Day 35` — Advanced CSS Selectors**
Revisits selectors at a deeper level: attribute selectors (`[type="text"]`, `[href^="https"]`), `:not()`, `:is()`, `:where()`, and chaining pseudo-classes for highly precise targeting without touching the HTML structure.

**`Day 36` — Multi-Color Themed Website with CSS Variables**
Applies CSS custom properties to build a themed navbar where swapping two root variables (primary and secondary color) repaints the entire page instantly. This is the practical foundation of every CSS design token system and dark/light mode implementation.

**`Day 38` — Flexbox**
A comprehensive Flexbox reference built around a live demo: `display: flex`, `flex-direction`, `justify-content`, `align-items`, `align-self`, `flex-wrap`, `flex-flow`, `gap` (including `row-gap` and `column-gap`), `order`, `flex-grow`, and `flex-shrink`. Commented-out property variations make it easy to toggle between approaches and observe the difference directly.

**`Day 39` — CSS Grid**
Introduces `display: grid` with `grid-template-columns` (using `repeat()`, `minmax()`, `fr` units, and named grid lines), `grid-template-rows`, `gap`, `justify-items`, `align-items`, and individual item placement via `grid-column` and `grid-row`. Split across two files — `grid1.html` covers track definition and placement, `grid2.html` explores additional layout scenarios.

**`Day 40` — Full Page Layout**
Brings CSS positioning, Flexbox, and semantic HTML together to build a complete page from scratch: a sticky `<header>` with `<nav>`, a `<main>` content area with two `inline-block` side columns, a centred text callout box, a fixed floating action button (orange circle, bottom-right), and a `<footer>`. A practical synthesis of everything covered up to this point.

**`Day 42` — CSS Transform**
Covers the `transform` property in full: `rotate()`, `rotateZ()`, `skewX()`, `skewY()`, `translateX()`, `translateY()`, `scale()`, and `transform-origin`. Demonstrates chaining multiple transform functions in a single rule and includes a `demo.html` with extended interactive examples alongside the main lesson file.

**`Day 43` — CSS Effects**
Covers finishing-touch properties: `box-shadow` (with multiple shadow layers), `text-shadow`, `opacity`, `outline`, and cursor overrides. Small details that significantly elevate the perceived quality of a UI.

**`Day 45` — CSS Transitions**
Introduces smooth, declarative property changes: `transition-property`, `transition-duration`, `transition-timing-function` (including hand-tuned `cubic-bezier()` curves), and `transition-delay`. Demonstrates the shorthand syntax and how transitions are triggered cleanly via class toggling — no JavaScript required.

**`Day 46` — CSS Animations**
Covers `@keyframes` with both `from/to` and percentage-based keyframe stops. Demonstrates the full animation shorthand: `animation-name`, `animation-duration`, `animation-iteration-count`, `animation-timing-function`, `animation-delay`, `animation-direction`, and `animation-play-state`. Shows how to run two named animations simultaneously on the same element with independent timing.

**`Day 47` — Clone Project: UltraEdit Download Page**
A full pixel-level clone of a real commercial software product's download page. Includes a sticky navigation bar, CSS Grid for the multi-language download button matrix, and a clean two-section layout with hero copy and a version download grid. The exercise focuses on reverse-engineering a production UI and rebuilding it entirely from scratch — a direct, practical frontend skill.

**`Day 49` — Object-Fit and Object-Position**
Covers `object-fit: cover`, `fill`, `contain`, `scale-down`, and `none` — the properties that control how an image or video fills its container — alongside `object-position` for anchoring. Essential knowledge for responsive image handling without distortion.

**`Day 50` — CSS Filters**
Applies `filter: blur()`, `brightness()`, `grayscale()`, `contrast()`, `sepia()`, `saturate()`, and `invert()` to images. Demonstrates how CSS filters transform visual presentation entirely in the browser, without modifying the source asset.

**`Day 51` — Advanced Animation: Bouncing Ball**
Combines `position: absolute` with two simultaneous `@keyframes` animations — one controlling the X-axis with `linear` timing and one controlling the Y-axis with `ease-out alternate` — to simulate a physically plausible bouncing ball. A classic animation challenge that tests precise understanding of independent axis control and timing function behaviour.

**`Day 53` — Clone Project: Netflix India Landing Page**
The most complex project in the repo. A full recreation of the Netflix India homepage, built with production-grade structure and styling:

- Sticky navigation bar with logo, language toggle button, and Sign In CTA
- Hero section with bold headline copy and email address capture input
- Four alternating feature sections (image/text, text/image) with embedded `<video>` elements using `autoplay loop muted`
- FAQ section styled entirely in CSS with SVG plus-icon indicators
- Multi-column footer with grouped navigation links
- Site-wide colour scheme driven by CSS custom properties
- Flexbox layout used throughout for all multi-column arrangements

This project demonstrates the ability to break down a real, production website and faithfully reconstruct its structure, layout, and component patterns from nothing.

---

## JavaScript — Bringing Pages to Life

The JavaScript section introduces programming fundamentals in the browser environment, building incrementally from basic syntax to a complete interactive mini-game.

**`Day 54` — JavaScript Introduction**
First contact with browser JavaScript: `alert()`, `confirm()`, `prompt()`, and `console.log()`. Introduces basic DOM manipulation — `document.title` and `document.body.style.backgroundColor` — to demonstrate that a running script has full access to the live page.

**`Day 55` — Variables and Data Types**
Covers `var`, `let`, and `const` with their scoping rules, and all primitive data types: `string`, `number`, `boolean`, `undefined`, and `null`. Introduces object literals with both dot notation and bracket notation for dynamic key access. Uses `typeof` to inspect and compare value types at runtime.

**`Day 56` — Conditionals and Operators**
Covers `if`, `else if`, `else`, and the ternary operator (`condition ? a : b`). Introduces all arithmetic operators (`+`, `-`, `*`, `/`, `**`, `%`), assignment shorthand (`+=`, `-=`), and the strict vs loose equality distinction (`===` vs `==`). Includes commented-out examples for every operator.

**`Day 57` — Loops**
Demonstrates all four loop constructs in JavaScript: `for` (counter-based), `for...in` (object key enumeration), `for...of` (iterable traversal, including strings character by character), `while`, and `do...while`. Each loop type is implemented with a concrete example and commented alternatives.

**`Day 58` — Functions**
Covers function declarations, parameters, default parameter values, explicit `return` statements, and ES6 arrow function syntax (`=>`). Demonstrates calling the same function with different argument counts, capturing return values in variables, and why arrow functions simplify callback-heavy code.

**`Day 59` — Faulty Calculator (Problem Statement)**
A commented problem specification for a programming challenge: build a calculator that intentionally performs the wrong operation 10% of the time, substituting `+` → `-`, `*` → `+`, `-` → `/`, and `/` → `**`. The file contains the spec only — no implementation — simulating a real-world coding prompt before solution development.

**`Day 60` — String Methods**
Covers string indexing, the `.length` property, template literals (backtick strings with `${}` interpolation), and key built-in string methods: `.toUpperCase()`, `.toLowerCase()`, `.slice()`, `.replace()`, and `.concat()`. Contrasts traditional `+` concatenation with template literals and shows when each is more readable.

**`Day 61` — Faulty Calculator Solution**
The complete implementation of the `Day 59` challenge. Uses `Math.random()` to determine at runtime whether the correct or wrong operation executes, an object literal as a `O(1)` operation lookup map for substitution, and `eval()` to execute the dynamically-built arithmetic expression string. User input is collected with `prompt()` and results delivered via `alert()`. The exercise covers randomness, object lookups, dynamic code execution, and user interaction all in one compact program.

---

## Getting Started

### Prerequisites

- Any modern browser (Chrome, Firefox, Edge) — for all HTML and CSS lessons
- [Node.js](https://nodejs.org/) v14+ — only for running the `.js` files in `Day 56`–`Day 61` as scripts

### Running HTML and CSS Lessons

No server needed. Open any day's folder and double-click `index.html` (or `grid1.html`, `bookmarkmanager.html`, `demo.html`, etc.) to view it directly in your browser.

### Running JavaScript Lessons (Node.js scripts)

```bash
node "Day 56/index.js"
node "Day 57/index.js"
node "Day 58/index.js"
node "Day 60/index.js"
```

> **Note:** `Day 61` uses `prompt()` and `alert()`, which are browser-only APIs and will not run in Node. Open `Day 61/index.html` in a browser to run the Faulty Calculator interactively.

### Installing Dependencies

```bash
npm install
```
---

## Repository Structure

```
Web-Development-Essentials/
│
├── .gitignore
├── package.json
│
├── Day 1/                    # First HTML page
├── Day 2/                    # Three-file webpage starter (HTML + CSS + JS)
├── Day 3/  – Day 14/         # Core HTML lessons
│
├── Day 15/ – Day 53/         # CSS lessons and clone projects
│   ├── Day 19/               # Colors (index.html + colors.html)
│   ├── Day 32/               # Card component (Flexbox + Google Fonts)
│   ├── Day 38/               # Flexbox deep dive
│   ├── Day 39/               # CSS Grid (grid1.html + grid2.html)
│   ├── Day 40/               # Full page layout
│   ├── Day 42/               # CSS Transform (index.html + demo.html)
│   ├── Day 47/               # UltraEdit download page clone
│   └── Day 53/               # Netflix India landing page clone
│       └── assets_/
│           ├── images_/      # bg.jpg, logo.svg
│           └── videos_/      # video1.m4v
│
├── Day 54/ – Day 61/         # JavaScript lessons
│   ├── Day 59/               # Faulty Calculator — problem statement
│   └── Day 61/               # Faulty Calculator — complete solution

```

---

## Concepts Reference

| Category | Topics Covered |
|---|---|
| **HTML Structure** | Document structure, headings, paragraphs, links, images, multimedia (`<audio>`, `<video>`, SVG) |
| **HTML Semantics** | `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>` |
| **HTML Forms** | Input types, labels, select, textarea, validation attributes |
| **HTML Tables** | `thead`, `tbody`, `colspan`, `rowspan` |
| **CSS Fundamentals** | Box model, selectors, specificity and the cascade, display, units, colors |
| **CSS Layout** | Flexbox, Grid, Position (`static / relative / absolute / fixed / sticky`), Float |
| **CSS Responsive** | Media queries, `vw`/`vh` units, `flex-wrap`, `minmax()`, `fr` units |
| **CSS Visual** | Custom properties (variables), transforms, transitions, animations, filters |
| **CSS Components** | Card component, navbar, hero section, FAQ accordion, multi-column footer |
| **JavaScript Core** | Variables, data types, operators, conditionals, loops, functions, scope |
| **JavaScript DOM** | `document.title`, `document.body.style`, `alert`, `prompt`, `confirm` |
| **JavaScript Built-ins** | `Math.random()`, `typeof`, `eval()`, string methods, object literals |
| **Clone Projects** | Netflix India homepage, UltraEdit download page |
| **Applied JS** | Faulty Calculator mini-game (randomness, object lookup maps, dynamic expressions) |

---

## Notes

- Every day folder is self-contained — lessons can be studied independently in any order.
- Commented-out code is intentional throughout the codebase. It preserves alternative approaches and makes the learning progression readable directly in the file.

---