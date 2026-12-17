# Product Requirements Document: Saltline Surfboards

- Repository: `w0031-saltline-surf`
- Concept: Surfboard shaping studio and coastal shop
- Owner: gtkrshnaaa
- Status: Implemented (v1)
- Design direction: Sun-bleached coastal poster with sand canvas, deep ocean teal, sunset orange, and bold rounded display type

## 1. Product Summary
Saltline Surfboards is a design stock surfboard shaping studio site with a board catalogue, board guide, shaping bay visit details, shaping journal, and quiver tray.

## 2. Goals
- Present boards with length, volume, fins, and best-use facts.
- Explain board families, volume, and ding care plainly.
- Support a quiver tray, saved favourites, and quick look.
- Create a sun-bleached coastal identity that feels hand-shaped and specific.

## 3. Non-Goals
- No user accounts, payments, or backend service in v1.
- No third-party booking, ticketing, or e-commerce API integrations.

## 4. Target Audience
Surfers of all levels, coastal visitors, and design-conscious readers looking for honest board guidance.

## 5. Brand and Visual Direction
Sand and shell paper, deep ocean teal, sunset orange, sun yellow accents, Passion One rounded display type with Outfit body copy, wave curves, and worn sticker details. This repository ships a bespoke `src/styles/site.css` with no shared stock template stylesheet.

## 6. Routes and Information Architecture
| Route | Purpose |
| --- | --- |
| `index.html` | Home with hero, featured items, story band, journal preview, and visit call to action |
| `pages/boards.html` | The board rack catalog with search, filters, and quiver |
| `pages/boards/<slug>.html` | Eight detail pages with facts, notes, and related items |
| `pages/journal.html` | Journal index |
| `pages/journal/<slug>.html` | Four full journal articles |
| `pages/guide.html` | Board Guide |
| `pages/visit.html` | Shaping Bay |

## 7. Content Model
- Catalog item: id, name, category, price, unit, badge, short copy, description, notes, story, four fact pairs (Length, Volume, Fins, Best for), three detail sections, tint, and Three.js model metadata.

## 8. MVP Features
- Home, catalog, eight detail pages, journal index and four articles, and 2 info pages.
- Live search, category filters, empty state reset, quick look modal with focus trap, favorites, and persistent quiver tray drawer.
- Eight procedural Three.js renders screenshotted through headless Chromium and optimized to 720px PNGs.
- Automated Playwright coverage and sealed 100/100 visual verification evidence.

## 9. Interaction and State
- Storage prefix: `saltline-surf` for favorites and quiver tray state in localStorage.
- Modal and drawer trap focus, close on Escape, and restore focus on close.

## 10. Accessibility and Performance
- Semantic landmarks, skip link, visible focus rings, live status region, and zero automated axe violations.
- Images use intrinsic dimensions, lazy loading below the fold, and compressed optimized PNG renders.

## 11. Technical Constraints
- Static HTML, modular CSS, and classic deferred JavaScript through `window.SaltlineSurfApp`.
- Works from `file://` and from an unprivileged nginx container with dynamic 50% host resource caps.
- Pinned dependencies: `@axe-core/playwright` 4.14.1, `@playwright/test` 1.65.2, `three` 0.187.0.

## 12. Implementation Status
All PRD routes, data models, interactions, Three.js item renders, automated checks, and sealed verification evidence are implemented in v1. Verification package: `tests/verifications/tasks/task-002-saltline-surf/VERIFICATION.md`.
