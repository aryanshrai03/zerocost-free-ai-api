<div align="center">

# ZEROCOST · <a href="https://zerocost.is-an.ai/" style="color:#C8F53F">zerocost.is-an.ai</a>

**Free models. Zero dollars.** Every AI model on [models.dev](https://models.dev) whose listed price is **$0 in and $0 out per 1M tokens** — who serves it, what it can do, and how to find it. One offline HTML file.

<img src="docs/banner.svg" alt="ZEROCOST — Free models. Zero dollars. 252 free models, 73 providers, 531 zero-priced endpoints, 38 labs and model families. One file, 100% offline." width="100%">

[![Free models](https://img.shields.io/badge/free_models-252-C8F53F?style=flat-square&labelColor=14150F)](#-the-catalog-at-a-glance)
[![Providers](https://img.shields.io/badge/providers-73-BFE0FF?style=flat-square&labelColor=14150F)](#providers-with-the-largest-free-shelves)
[![Zero-priced endpoints](https://img.shields.io/badge/zero--priced_endpoints-531-FF5A2A?style=flat-square&labelColor=14150F)](#totals)
[![Labs](https://img.shields.io/badge/labs_%26_families-38-C8F53F?style=flat-square&labelColor=14150F)](#labs--model-families)
[![Snapshot](https://img.shields.io/badge/snapshot-2026--12--29-F1ECDF?style=flat-square&labelColor=14150F)](#data-snapshot)
[![One file](https://img.shields.io/badge/one_file-zero_requests_after_load-C8F53F?style=flat-square&labelColor=14150F)](#offline-packaging)
[![Data](https://img.shields.io/badge/data-models.dev-FF5A2A?style=flat-square&labelColor=14150F)](https://models.dev)
[![License](https://img.shields.io/badge/license-MIT-BFE0FF?style=flat-square&labelColor=14150F)](LICENSE)

[What is this?](#-what-is-zerocost) · [Quick start](#-quick-start) · [Screenshots](#-screenshots) · [Features](#-features) · [Catalog](#-the-catalog-at-a-glance) · [How it works](#-how-it-works) · [Refreshing](#-refreshing-the-snapshot) · [Contributing](#-contributing) · [FAQ](#-faq)

<sub>Snapshot <b>29 Dec 2026</b> · Source <a href="https://models.dev/api.json?type=all">models.dev/api.json?type=all</a> · No build step · No dependencies · No trackers · Works from <code>file://</code></sub>

</div>

---

## Contents

- [✨ What is ZEROCOST?](#-what-is-zerocost) — the idea, the numbers, and why another free-AI list
- [🚀 Quick start](#-quick-start) — open the file, or serve it locally / host it
- [🖼️ Screenshots](#-screenshots) — desktop and mobile views
- [🧭 Features](#-features) — views, search, filters, sheets, deep links, export, design, accessibility
- [📊 The catalog at a glance](#-the-catalog-at-a-glance) — totals, top providers, most widely offered models, labs, capabilities
- [🧠 How it works](#-how-it-works) — snapshot, the definition of "free", grouping, lab inference, embedded schema, routing
- [🔄 Refreshing the snapshot](#-refreshing-the-snapshot) — how the data was built and how to rebuild it
- [🗂️ Project structure](#-project-structure) — what every file in this repo is
- [🎨 Customizing](#-customizing) — theme tokens, copy, labels, filters and sorts
- [♿ Accessibility & performance](#-accessibility--performance) — what is implemented and what was measured
- [⚠️ Known limitations](#-known-limitations) — honest notes about the data and the page
- [🤝 Contributing](#-contributing) — where fixes belong, rules, checklist, ideas
- [❓ FAQ](#-faq) — is it really free, why is X missing, can I use it on my site…
- [🙏 Acknowledgements](#-acknowledgements) — models.dev, typefaces, README inspiration
- [📄 License & disclaimer](#-license--disclaimer) — MIT, data, trademarks, no warranty

---

## ✨ What is ZEROCOST?

**ZEROCOST** (repo: **`zerocost-free-ai-tokens`**) is a single-page, offline **almanac of free AI models**. It takes the public [models.dev](https://models.dev) catalog, keeps only the provider endpoints whose listed price is **$0 input and $0 output per 1 million tokens**, and turns that slice into something you can actually browse:

- **Start from a model** → see every provider that serves it for $0, each with that provider's own model ID, context window, max output, and docs link.
- **Flip to a provider** → see its entire free shelf, how much of its catalog is free, and jump from any row into the shared model card.

Everything ships in **one `index.html`**. The snapshot, all 73 provider logos, and all 7 font files are embedded, so the page makes **zero network requests after load** and works from a double-click, a USB stick, an email attachment, or any static host.

> [!TIP]
> **Just want to look?** Open [`index.html`](index.html) — no install, no server, no internet. Press <kbd>/</kbd> to search, or jump straight to a model with a deep link: `index.html#/model/zhipuai%2Fglm-5.3-flash`.

### The numbers

| | |
| --- | --- |
| **252** free models | Distinct model groups offered at $0 by at least one provider |
| **73** providers | Out of 332 providers in the source catalog on snapshot day |
| **531** zero-priced endpoints | Provider-specific listings with `$0 in` and `$0 out` per 1M tokens |
| **38** named labs & families | Plus 50 models with no canonical lab, grouped as *Provider-specific* |
| **107** models with ≥ 1M context | 206 have ≥ 128K; 14 publish no context size, 23 no max output |
| **73 / 73** logos embedded | 7 font files embedded; **0** external requests at runtime |
| **1** file | `index.html`, 612 KB (598 KiB) |

### Why another free-AI list?

Most free-model lists are hand-edited Markdown: great for discovery, but the model view and the provider view drift apart, IDs go stale silently, and you can't filter or sort them. ZEROCOST takes the opposite route:

- **One source of truth.** Both views are projections of the same embedded snapshot, so "GLM-5.3-Flash is free at 11 providers" and each provider's shelf can never disagree.
- **Two directions, one click.** Most lists only go one way (provider → models, or model → providers). Here the two views are peers, and every detail sheet links across to the other one.
- **Provider-specific truth.** Every free endpoint shows the **provider's own model ID** (what you actually put in the `model` field), not just the canonical name — plus that endpoint's own context and output limits, which often differ from the model's headline numbers.
- **Use it where you are.** No server, no API keys, no build chain, no network. Filter, sort, copy the ID, copy a deep link, or export the filtered list as Markdown.
- **Honest scope.** It lists **list-price $0** only. Rate limits, sign-up requirements, and free-tier caps are not in models.dev's cost fields — each provider's docs are linked, and the [limitations](#-known-limitations) say so plainly.

---

## 🚀 Quick start

### 1. Open it

Get the repository (clone it, download the ZIP, or copy the folder), then open **`index.html`** in any modern browser:

| OS | Command |
| --- | --- |
| Windows | `start index.html` (or just double-click it) |
| macOS | `open index.html` |
| Linux | `xdg-open index.html` |

That's it. No `npm install`, no build step, no dev server, no API key.

### 2. Optional: serve it locally

Some people prefer a real origin (for clipboard APIs, browser profiles, or sharing over LAN):

```bash
# Python 3
python -m http.server 8080

# or Node 18+
npx serve -l 8080 .
```

Then visit <http://localhost:8080/>. It behaves identically to the `file://` version.

### 3. Optional: host it

`index.html` is a complete static site. Drop the repo on **GitHub Pages** (Settings → Pages → deploy from branch, root), **Cloudflare Pages**, **Netlify**, **Vercel**, or any bucket / nginx box. Nothing needs configuring.

### 4. Deep links

| URL | Opens |
| --- | --- |
| `index.html` or `index.html#/models` | **By model** view (default) |
| `index.html#/providers` | **By provider** view |
| `index.html#/model/zhipuai%2Fglm-5.3-flash` | Model sheet for GLM-5.3-Flash (11 providers) |
| `index.html#/provider/openrouter` | Provider sheet for OpenRouter (23 free models) |

**Requirements:** a modern evergreen browser (Chrome/Edge, Firefox, Safari — roughly 2021 or newer) with JavaScript enabled. No IE. See [browser support](#browser-support).

---

## 🖼️ Screenshots

Desktop (1440 × 900, rendered from the shipped file):

| By model — 252 cards, filter chips, provider logo stacks | By provider — 73 cards with free-model counts, top-5 previews and docs links |
| --- | --- |
| ![By model view](docs/models-view.jpg) | ![By provider view](docs/providers-view.jpg) |
| **Model detail** — specs, capabilities, and every free endpoint grouped by provider | **Provider detail** — free share, catalog context, and the full A–Z shelf |
| ![GLM-5.3-Flash model sheet](docs/model-detail.jpg) | ![OpenCode provider sheet](docs/provider-sheet.jpg) |
| **Provider picker** — searchable spotlight filter for one provider | **Home** — hero, ledger, rotating $0.00 seal |
| ![Provider picker open over the model grid](docs/provider-picker.jpg) | ![Home page hero and ledger](docs/banner.jpg) |

Mobile (390 × 844, same file):

| By model | Model detail | By provider |
| --- | --- | --- |
| ![Mobile model cards](docs/mobile-models.jpg) | ![Mobile model sheet](docs/mobile-detail.jpg) | ![Mobile provider cards](docs/mobile-providers.jpg) |

---

## 🧭 Features

### Two views, one catalog

| | **By model** (default) | **By provider** |
| --- | --- | --- |
| One card per… | free model group (canonical ID) | provider with at least one $0 model |
| Card shows | lab tile + lab name, catalog number (`№ 085`), model name, description, context, max output, release date, the first 4 capability tags (+N), stack of up to 4 provider logos, provider count | provider logo, name, free model count, zero-cost endpoint count, catalog size, top 5 free models by context, docs link, `FREE` count badge |
| Click / <kbd>Enter</kbd> | model detail sheet | provider detail sheet |
| Default sort | Most providers | Most free models |
| Toggle | Segmented control in the deck, or `#/models` / `#/providers` | |

Both views share search, capability chips, the provider spotlight, and the reset button. Switching views keeps your current query, capability, and provider filter.

### Search

- **Tokenized AND search** — type `gemma vision` (1 match), `kimi coding` (10), `glm free` (9), `opencode reasoning` (26) or `deepseek` (12); every word must match somewhere. Search covers text (names, IDs, labs, families, descriptions, providers), not numeric specs — `deepseek 1m` matches nothing.
- **What gets searched (models):** display name, canonical key, lab name, family, description, provider names, and every endpoint's provider model ID and raw name.
- **What gets searched (providers):** provider name, ID, docs URL, every free model's name/key/lab in its shelf, and every endpoint ID.
- **Debounced** at 70 ms so fast typing doesn't re-render the grid on every keystroke.
- **`/`** focuses and selects the search box from anywhere (ignored while typing in an input). **`Esc`** clears the search when the box is focused and non-empty.
- Clear button (`×`) appears inside the field; the results header rewrites itself to **12 free models** with the sub-line `of 252 free models · search: “deepseek” · sorted by most providers`.
- **Empty state:** a tilted `$0?` card — *"No free match for that."* — with a **Clear all filters** button.

### Capability filters

Single-select chips with live counts, computed from the snapshot at boot:

| Chip | Matches | Models |
| --- | --- | ---: |
| **All** | everything | 252 |
| **Tools** | `tool_call` / function calling flag | 208 |
| **Reasoning** | `reasoning` flag | 188 |
| **Vision** | image accepted as input | 136 |
| **Audio** | audio accepted as input **or** produced as output | 22 |
| **Video** | video accepted as input **or** produced as output | 65 |
| **Open weights** | `open_weights` flag | 129 |

- In the **provider view**, the same chips test the provider's aggregated free shelf: a provider matches if *any* of its free endpoints has the capability. The number printed on each chip always counts **model groups**, whichever view you are in.
- Chips are `aria-pressed` toggle buttons and combine with search and the provider spotlight.

### Provider spotlight

- The **All providers** button opens a searchable popover listing all 73 providers with their free-model counts, above a **✦ All providers** reset row.
- Pick a provider to narrow the catalog to it: in the model view you see that provider's free models; in the provider view you see that single provider card. The button then shows the provider's logo and name.
- **Keyboard:** <kbd>↓</kbd> in the search box moves into the list; <kbd>↑</kbd>/<kbd>↓</kbd> move through rows (<kbd>↑</kbd> from the first row returns to the search box); <kbd>Enter</kbd> on a focused row picks it; <kbd>Esc</kbd> closes and returns focus to the button.
- **One quirk to know:** pressing <kbd>Enter</kbd> *inside the search box* activates the list's first row, which is always **✦ All providers** (clearing the spotlight) — press <kbd>↓</kbd> first to reach the matching providers.
- Focus moves to the search box when the picker opens and returns to the trigger button when it closes; clicking outside also closes it. It is an ARIA listbox/dialog pair (`aria-haspopup`, `aria-expanded`, `role="listbox"`, `role="option"`).

### Sorting

| View | Options (in order) | Tie-breakers, in order |
| --- | --- | --- |
| **By model** | **Most providers** (default) · Biggest context · Newest first · Name A–Z | Most providers → name (numeric-aware) · Biggest context → more providers · Newest first → bigger context · Name only |
| **By provider** | **Most free models** (default) · Newest model · Name A–Z | Most free models → name · Newest model → more free models · Name only |

"Name A–Z" uses numeric-aware collation, so `GLM-5.2` sorts before `GLM-5.3` and `Kimi K2.5` before `Kimi K3`.

### Model detail sheet

Opening a model card pushes a history entry and shows a full-screen sheet with:

- **Eyebrow** — lab initials tile, lab name, model type (`Text model`, `Image gen`, `Embedding`…), and status when set (`Beta`, `Deprecated`).
- **Title**, the canonical key as a code chip, and a **Copy ID** button.
- **Description** (cleaned from the catalog; fallback *"No description in the catalog yet."*).
- **Capability tags** — Tools, Reasoning, Vision, Audio, Video, Open weights, PDF in, Image out, Video out, Audio out, plus type/status tags.
- **Info grid** — Context window (max), Max output (max), Released, Input → Output (unioned modalities, e.g. `Image + PDF + Text + Video → Text`), Family, List price (`$0 in · $0 out / 1M`).
- **Free at N providers / M zero-priced endpoints** — one group per provider, A–Z:
  - provider logo, name, **Docs ↗** (opens the provider's real documentation in a new tab) and **Provider shelf →** (opens that provider's sheet *nested on top*);
  - one row per provider-specific endpoint: the provider's own model ID in a code chip, **Copy**, optional `deprecated`/`beta`/type tag, and `ctx X out Y` for **that endpoint**.
- Aggregated values at the top (context, output, modalities, capabilities) are the **maximum/union across endpoints**; each row below shows that endpoint's real limits.

### Provider detail sheet

- **Header** — eyebrow (`Provider · 60 free models · 60 zero-priced endpoints`), extra-large logo tile, provider name, provider ID chip, **Docs ↗** button with the shortened docs URL.
- **Plain-language summary generated from the data**, e.g. *"OpenCode lists 60 free models on models.dev — 60 zero-priced endpoints at $0 in and $0 out per 1M tokens. Its full catalog in this snapshot has 170 models, so 110 models here are paid or unpriced and stay out of this index."*
- **Info grid** — Free models, Zero-cost endpoints, Catalog size, Free share of catalog (e.g. `35%`), Newest free release, List price.
- **The free shelf** — every free endpoint A–Z by model name: the model name is a button that opens the model sheet (nested), followed by the endpoint ID + **Copy**, tags, and `ctx … · out …`.

**Nesting & history.** Provider → model → provider → model… each step adds a history entry with an increasing `depth`. **Back** (button, <kbd>Esc</kbd>, or browser Back) unwinds one step, so from a deep link you land on the list view; from a nested sheet you land on the sheet you came from. Forward re-opens sheets.

### Copy, links & Markdown export

| Action | Where | Behaviour |
| --- | --- | --- |
| **Copy ID** | Model sheet, endpoint rows, provider shelf rows | Copies the canonical key or the provider's model ID; flashes `Copied` |
| **Copy link** | Sheet top bar | Copies the absolute deep link (origin + path + hash) for the open sheet |
| **Copy list as Markdown** | Results header, both views | Copies the *currently filtered and sorted* list to the clipboard as Markdown (~97 KiB / 1,527 lines for the whole model view); confirms with a toast and `Copied ✓` |

**Markdown export format** — model view, unfiltered (99,138 characters · 1,527 lines):

```markdown
# Free AI models on models.dev — 29 Dec 2026 snapshot

_Listed price: input $0 and output $0 per 1M tokens. Plans, rate limits and terms vary by provider._

## 252 free models · 73 providers · 531 zero-priced endpoints in catalog

### GLM-5.3-Flash
- Canonical ID: `zhipuai/glm-5.3-flash` · Lab: Zhipu AI · Z.ai · Context: 1M · Max output: 131K · Released: 2026-08-26
- Free at 11 providers:
  - AIHubMix (https://docs.aihubmix.com): `coding-glm-5.3-flash-free` [ctx 1M, out 131K]
  - OpenCode (https://opencode.ai/v2/docs/console/models/): `glm-5.3-flash-free` [ctx 200K, out 32K, deprecated]
  ...
```

With a filter active, a `_Filter: search: “deepseek” · capability: reasoning_` line is added. The provider view exports provider sections (`### OpenCode`, provider ID + docs URL, counts, then one bullet per free endpoint sorted A–Z by model name).

**Clipboard fallback:** uses `navigator.clipboard.writeText` when available in a secure context and falls back to a hidden textarea + `document.execCommand('copy')`; if both are blocked the toast says so (and suggests selecting the ID or copying from the address bar) instead of failing silently.

### Deep links & routing

| Route | Meaning |
| --- | --- |
| `#/models` (or empty hash) | Model view; the default |
| `#/providers` | Provider view |
| `#/model/<encodeURIComponent(key)>` | Model sheet, e.g. `#/model/zhipuai%2Fglm-5.3-flash` |
| `#/provider/<encodeURIComponent(id)>` | Provider sheet, e.g. `#/provider/openrouter` |

- Unknown route names fall back to the model view; unknown model/provider IDs open a **404 sheet** (*"Nothing free here."*) that explains the ID wasn't found in the 29 Dec 2026 snapshot and offers **← Back to the index**.
- **Cold deep links open over their natural base view** — `#/model/…` renders the model view underneath, `#/provider/…` renders the provider view. Closing a deep-linked sheet replaces the hash with that base view (`#/models` or `#/providers`) rather than leaving the site.
- `document.title` follows the open sheet (`GLM-5.3-Flash — free at 11 providers · ZEROCOST`), and is restored on close.
- **Not in the URL:** search text, capability chip, spotlight provider, and sort choice. Reloading returns to the default filters (deep links always open the unfiltered catalog).

### Design

An editorial "print catalog meets risograph" look, built from CSS custom properties and no image files (the dotted paper and film grain are CSS gradients plus an inline SVG noise filter; the only images are the embedded provider logos):

- **Palette** — warm paper `#F1ECDF`, ink `#14150F`, lime `#C8F53F`, flame `#FF5A2A`, sky `#BFE0FF`, plus warm card `#FCF9F1`.
- **Type** — [Instrument Serif](https://fonts.google.com/specimen/Instrument+Serif) for display, [Instrument Sans](https://fonts.google.com/specimen/Instrument+Sans) for body, [IBM Plex Mono](https://fonts.google.com/specimen/IBM+Plex+Mono) for labels and IDs — all embedded as Latin-subset WOFF2.
- **Details** — dotted paper grid, film-grain overlay, a rotating `$0.00 / 1M TOKENS` seal with circular text on an SVG path (26 s loop), hard offset shadows (`4px 4px 0 ink`), 1.5 px ink borders, a tilted `$0` brand tile, a scrolling fact ticker (pauses on hover), count-up ledger numbers (1.1 s), and card entrances staggered 24 ms apart (for the first 11 cards).
- **Logos** — real provider marks from `models.dev/logos` embedded as data URIs, with a tinted two-letter monogram underneath as fallback, so tiles never look broken.
- **Responsive** — the card grid is `auto-fill` with a 330 px minimum: 3 columns on a wide desktop, 2 on tablets and small laptops, 1 on phones (the provider grid uses 470 px cards, so 2 across on desktop). At ≤ 900 px the hero collapses to one column, the seal shrinks to 122 px, the snapshot date in the top bar hides and the footer goes 2-up; at ≤ 760 px the sticky control deck un-sticks and stacks, the ledger becomes 2 × 2 and sheet button labels collapse to icons; at ≤ 560 px the brand subtitle hides, the seal drops to 104 px, the hero title scales down and the footer becomes a single column.

### Accessibility

- Semantic landmarks (`header`, `main`, `footer`, `aside`), one `h1`, logical `h2`/`h3` hierarchy, **skip link** to the results (`#main`) that moves focus, not just scroll.
- **Keyboard-first cards:** every card is an `<article role="button" tabindex="0">` with an `aria-label` describing what it opens and <kbd>Enter</kbd>/<kbd>Space</kbd> activation; shelf model names are real `<button>`s, and chips, tabs, copy buttons and links are focusable in DOM order.
- **Sheet dialog:** `role="dialog"`, `aria-modal="true"`, labelled by its title, focus moved to the sheet on open, **focus trap** on <kbd>Tab</kbd>/<kbd>Shift+Tab</kbd>, body scroll locked (`overflow: hidden`), and focus restored to the element that opened it on close.
- **Live regions & state:** `aria-live="polite"` on the results grid (`aria-busy` toggled around renders) and on the toast; the view toggle is a `tablist`/`tab` pair with `aria-selected` and `aria-controls`; chips expose `aria-pressed`; the picker button exposes `aria-haspopup`/`aria-expanded`, and its list is a `role="listbox"` of `role="option"` rows.
- **Visible focus** rings (3 px flame outline, 3–4 px offset) on every interactive element; `:focus-visible` so mouse clicks stay clean.
- **Reduced motion:** under `prefers-reduced-motion: reduce`, the ticker, hero rise, seal rotation and card-entrance animations are switched off, other animations and transitions are reduced to instant, and the ledger count-up jumps straight to its final values.
- **No colour-only signals:** statuses and capabilities are text tags, not just coloured dots.
- **Esc layering:** picker → sheet → clear search, never two things at once.

### Offline packaging

- **Logos** — 73 SVGs → data URIs inside the snapshot (185.8 KB of the snapshot's 315.4 KB) → injected once at boot as a single `<style id="logo-css">` with 73 rules (`.plogo.lg-<id>{background-image:url(...)}`). Tiles render a tiny `<span>`, not an `<img>` per tile.
- **Fonts** — 7 Latin WOFF2 faces (146.7 KiB raw → ~200 KB as base64) declared with `@font-face` data URIs inside `<style id="fonts">` (202.6 KB including the rules). No Google Fonts request at runtime, no layout shift on load, no flash of fallback text.
- **Favicon** — an inline SVG data URI (`$0` on ink).
- **Total payload** — `index.html` is **612,328 bytes** (598 KiB): fonts 202.6 KB, snapshot 315.4 KB (of which 185.8 KB is logo data URIs), CSS 34.8 KB, app JS 49.5 KB, markup 9.0 KB. The only outbound network activity is a click on an `<a>` (models.dev, provider docs, none automatic).

---

## 📊 The catalog at a glance

All figures are from the embedded snapshot (`updated: 2026-12-29`), computed by the page's own catalog builder. `cost.input === 0 && cost.output === 0` is the filter.

### Totals

| Metric | Count |
| --- | ---: |
| Providers in the raw models.dev catalog | 332 |
| Providers with at least one $0 model | **73** |
| Zero-priced endpoints (`$0 in` · `$0 out` per 1M tokens) | **531** |
| Distinct free model groups | **252** |
| Named labs & model families | **38** |
| Models without a canonical lab (*Provider-specific*) | 50 |
| Models offered free by exactly one provider | 140 |
| Models offered free by 2 providers | 63 |
| Models offered free by 3–5 providers | 34 |
| Models offered free by 6+ providers | 15 |
| Providers with exactly one free model | 15 |
| Largest single free shelf | OpenCode — 60 free models |
| Most widely offered free model | GLM-5.3-Flash — 11 providers |

### Capabilities & modalities

**Capability chips** (counts over all 252 model groups):

| Capability | Models | Share |
| --- | ---: | ---: |
| Tools (function calling) | 208 | 83% |
| Reasoning | 188 | 75% |
| Vision (image input) | 136 | 54% |
| Open weights | 129 | 51% |
| Video (in or out) | 65 | 26% |
| Audio (in or out) | 22 | 9% |

**Modalities** (a model can accept several inputs; counts are per model group, union across endpoints):

| Input | Models | Output | Models |
| --- | ---: | --- | ---: |
| Text | 248 | Text | 240 |
| Image | 136 | Image | 8 |
| Video | 62 | Audio | 5 |
| PDF | 43 | Video | 3 |
| Audio | 20 | | |

**Model types** (`type` field in models.dev):

| Type | Models | Notes |
| --- | ---: | --- |
| *(unset — chat / text / multimodal LLMs)* | 228 | No type tag on cards; the sheet eyebrow reads "Text model" |
| Decision | 8 | Routing / classification-style entries, tagged "Decision" |
| Image gen | 7 | Tagged "Image gen" |
| Transcription | 3 | |
| Video gen | 3 | Tagged "Video gen" |
| Embedding | 2 | |
| Speech | 1 | |

**Status:** 198 models have no status flag, **3** are marked `beta`, and **51** are marked `deprecated` (all of their free endpoints are deprecated). Deprecated models stay listed because their endpoints are still $0 in the snapshot — they carry a flame-bordered `Deprecated` tag on cards and rows.

**Context window distribution:**

| Context | Models |
| --- | ---: |
| ≥ 1M tokens | 107 |
| 256K – < 1M | 60 |
| 128K – < 256K | 39 |
| < 128K | 32 |
| Not published (`—`) | 14 |
| **Largest** | **5M** — `raven-1` |

### Providers with the largest free shelves

| # | Provider | Free models | Zero-cost endpoints | Catalog size | Free share |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [OpenCode](https://opencode.ai/v2/docs/console/models/) | 60 | 60 | 170 | 35% |
| 2 | Alibaba Token Plan | 30 | 31 | 31 | 97% |
| 3 | Alibaba Token Plan (China) | 30 | 31 | 31 | 97% |
| 4 | [GitLab Duo](https://docs.gitlab.com/user/duo_agent_platform/) | 28 | 28 | 28 | 100% |
| 5 | [Nvidia](https://docs.api.nvidia.com/nim/) | 23 | 23 | 23 | 100% |
| 6 | [OpenRouter](https://openrouter.ai/models) | 23 | 23 | 436 | 5% |
| 7 | Kilo Gateway | 21 | 21 | 477 | 4% |
| 8 | SCNet Token Plan | 19 | 19 | 19 | 100% |
| 9 | QVAC | 18 | 18 | 18 | 100% |
| 10 | Volcengine Ark Coding Plan | 15 | 17 | 17 | 88% |
| 11 | [AIHubMix](https://docs.aihubmix.com) | 15 | 15 | 156 | 10% |
| 12 | AMD Token Factory (China) | 13 | 13 | 13 | 100% |
| 13 | OpenCode Go | 11 | 12 | 56 | 20% |
| 14 | MiniMax Token Plan (minimax.cn) | 11 | 11 | 11 | 100% |
| 15 | MiniMax Token Plan (minimax.io) | 11 | 11 | 11 | 100% |

<sub>Free share = free models ÷ catalog size on models.dev. "Zero-cost endpoints" can exceed "free models" when one provider lists the same model under more than one ID (or marks a subset deprecated). 73 providers are listed in the app; 15 of them have a single free model, and the smallest shelves (1–3 models) include Reflection, Qiniu, OVHcloud AI Endpoints and others. Docs links above are the snapshot's `doc` URLs where present.</sub>

### Most widely offered free models

The same model free at many providers is free *failover*. Top 15 by provider count:

| # | Model | Lab | Free at | Context | Max output | Capabilities |
| ---: | --- | --- | ---: | ---: | ---: | --- |
| 1 | **GLM-5.3-Flash** `zhipuai/glm-5.3-flash` | Zhipu AI · Z.ai | 11 | 1M | 131K | Tools · Reasoning · Vision · Open weights |
| 2 | **GLM-5.3** `zhipuai/glm-5.3` | Zhipu AI · Z.ai | 10 | 1M | 131K | Tools · Reasoning · Open weights |
| 3 | **Nemotron 3.5 Lightning 30B A3B** `nvidia/nemotron-3.5-lightning` | NVIDIA | 10 | 1M | 1M | Tools · Reasoning · Open weights |
| 4 | **Gemma 4 31B IT** `google/gemma-4-31b-it` | Google | 10 | 262K | 32.8K | Tools · Reasoning · Vision · Open weights |
| 5 | **DeepSeek V4 Flash 0731** `deepseek/deepseek-v4-flash-0731` | DeepSeek | 9 | 1M | 393K | Tools · Reasoning · Open weights |
| 6 | **DeepSeek V4.1 Flash 1214** `deepseek/deepseek-v4.1-flash-1214` | DeepSeek | 9 | 1M | 393K | Tools · Reasoning · Vision · Open weights |
| 7 | **Nemotron 3 Ultra 550B A55B** `nvidia/nemotron-3-ultra-550b-a55b` | NVIDIA | 8 | 1M | 128K | Tools · Reasoning · Open weights |
| 8 | **DeepSeek V4.1 Flash 1017** `deepseek/deepseek-v4.1-flash-1017` | DeepSeek | 7 | 1M | 393K | Tools · Reasoning · Vision · Open weights |
| 9 | **Kimi K3.1 Pro** `moonshotai/kimi-k3.1-pro` | Moonshot AI | 7 | 1M | 1M | Tools · Reasoning · Vision · Open weights |
| 10 | **Qwen4 35B-A3B** `alibaba/qwen4-35b-a3b` | Alibaba · Qwen | 7 | 1M | 1M | Tools · Reasoning · Vision · Open weights |
| 11 | **DeepSeek V4 Flash** `deepseek/deepseek-v4-flash` | DeepSeek | 7 | 1M | 384K | Tools · Reasoning · Open weights |
| 12 | **GLM-4.7-Flash** `zhipuai/glm-4.7-flash` | Zhipu AI · Z.ai | 7 | 203K | 131K | Tools · Reasoning · Open weights |
| 13 | **GLM-5.4** `zhipuai/glm-5.4` | Zhipu AI · Z.ai | 6 | 1M | 131K | Tools · Reasoning · Vision · Open weights |
| 14 | **MiMo-V2.6-Flash** `xiaomi/mimo-v2.6-flash` | Xiaomi | 6 | 1M | 131K | Tools · Reasoning · Vision · Open weights |
| 15 | **Nemotron 3 Nano Omni 30B A3B Reasoning** `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` | NVIDIA | 6 | 256K | 65.5K | Tools · Reasoning · Vision · Open weights |

<sub>Context and max output are the maximum across all free endpoints of that model. Individual endpoints can be lower — open the model sheet to see each provider's limits and IDs.</sub>

### Labs & model families

38 named labs, plus one *Provider-specific* bucket for models whose ID carries no lab prefix or recognizable family:

| Lab / family | Models | Lab / family | Models |
| --- | ---: | --- | ---: |
| Alibaba · Qwen | 32 | MiniMax | 14 |
| OpenAI | 21 | NVIDIA | 13 |
| Anthropic | 13 | Zhipu AI · Z.ai | 11 |
| DeepSeek | 10 | Moonshot AI | 10 |
| Google | 8 | Xiaomi | 7 |
| ByteDance Seed | 6 | InclusionAI | 6 |

<sub>Top 12 named labs shown. The other <b>26 named labs</b> cover 51 models (Cohere 5, Meta 5, Recursive 4, Meituan 4, Tencent 3, Poolside 3, OpenBMB 3, Reflection 2, Mistral AI 2, Amazon 2, Thinking Machines 2, StepFun 2, and one each from xAI, Upstage, Liquid AI, Arcee AI, Prism ML, Subquadratic, LangChain, Particle AI, DeepReinforce, TypeSafe, KwaiPilot, Black Forest Labs, SDAIA, Sentence Transformers). The remaining <b>50 models</b> are <i>Provider-specific</i> — mostly stealth, gateway, or fine-tuned entries without a canonical lab. Labs are inferred; see <a href="#lab-inference">Lab inference</a>.</sub>

---

## 🧠 How it works

### Data snapshot

| | |
| --- | --- |
| Source | <https://models.dev/api.json?type=all> |
| Snapshot date | **2026-12-29** (`updated` in the embedded snapshot) |
| Raw payload | ~7.4 MB JSON · **332** providers on snapshot day |
| After filtering | **73** providers · **531** zero-priced entries · **252** model groups |
| Embedded as | `const SNAPSHOT = { updated, source, providers, entries }` inside `index.html` |
| Logos | `https://models.dev/logos/{provider}.svg` → 73/73 fetched → data URIs stored in `providers[id][3]` |
| Upstream project | [anomalyco/models.dev](https://github.com/anomalyco/models.dev) — MIT-licensed open database of AI models |

The page never calls the API at runtime. Everything below is computed in the browser from that one constant.

### Defining "free"

A provider endpoint is included when the model's `cost` object exists and:

```js
cost.input === 0 && cost.output === 0
```

That is the **listed price per 1 million tokens**, nothing else. Models with no `cost` block, or with only one side at $0 (e.g. free input, paid output), are excluded entirely. A model that is free at Provider A and paid at Provider B appears once, with only Provider A's endpoint.

> [!IMPORTANT]
> "Free" here means **$0 list price in the snapshot**. It does not mean unlimited, instant, or unconditional. Rate limits, daily quotas, credit-card or phone verification, regional availability, coding-plan entitlements, and "free for a limited time" offers are not part of models.dev's `cost` fields. Each provider sheet links to that provider's docs so you can check the real terms.

### Grouping & aggregation

Each models.dev provider lists its own model IDs, each with an optional `canonical_model_id`. The almanac groups free endpoints into **model cards**:

```
key = canonical_model_id (when non-empty)  else  provider's model id
```

All zero-priced endpoints with the same key become **one** card, and every distinct provider among them counts toward **"free at N providers"**.

| Derived field | Rule |
| --- | --- |
| **Display name** | Most frequent cleaned variant across offers; cleaning strips a trailing `(Free)` and a leading `<Provider>: ` prefix |
| **Key / ID** | `key` above; shown as the canonical chip and used in `#/model/<key>` |
| **Description** | If the representative offer has a canonical ID and a description, its cleaned description; otherwise the longest cleaned description. Cleaning reduces Markdown links to their text, strips `**`, `__` and backticks, cuts at a late "Terms of service" sentence, and caps at 460 characters (with `…`) |
| **Context window** | **Max** `limit.context` across the group's endpoints (`—` when 0/unknown) |
| **Max output** | **Max** `limit.output` across the group's endpoints |
| **Release date** | Representative offer's `release_date`, else the newest date in the group |
| **Capabilities (flags)** | Bitwise **OR** across endpoints (tools, reasoning, attachment, open weights, structured output, temperature) |
| **Input / output modalities** | **Union** across endpoints, stored unique and alphabetically sorted (`a` audio, `i` image, `p` PDF, `t` text, `v` video — e.g. `"it"` = text + image) |
| **Status** | `deprecated` only if **every** endpoint is deprecated; `beta` if **any** endpoint is beta; otherwise blank |
| **Type** | First non-empty `type` among offers (`image`, `video`, `transcription`, `speech`, `embedding`, `decision`); when empty, no type tag is shown and the sheet eyebrow falls back to "Text model" |
| **Representative offer** | First non-deprecated offer with a canonical ID, else first with a canonical ID, else first non-deprecated, else the first offer |
| **Offer order** | Provider name A–Z, then provider model ID |
| **Catalog number** (`№ 085`) | Position after sorting all 252 groups by display name (numeric-aware) |

**Provider-level fields** mirror this: `freeCount` = distinct model keys in the provider's free shelf; `freeEndpoints` = number of free offers; `total` = the provider's full catalog size on models.dev; **free share** = `round(freeCount / total × 100)%`; newest free release = latest `release_date` among its free offers; capabilities/modalities = OR/union over its free offers.

### Lab inference

models.dev doesn't ship a single "lab" field, so each group gets a lab through this cascade (`inferLab`), first match wins:

1. **Canonical prefix** — if `canonical_model_id` contains `/`, the part before it is the lab, mapped through aliases: `deepseek-ai → deepseek`, `qwen → alibaba`, `~recursive` / `recursive → recursive`, `reflection → reflection`, `meituan → meituan`, `nvidia → nvidia`.
2. **Key prefix** — else if the provider model ID contains `/` and its prefix is a known alias, use it.
3. **Family map** — `gemma → google`, `glm → zhipuai`, `kimi → moonshotai`, `minimax` / `minimax-m → minimax`, `qwen-image*` / `qwen-plus → alibaba`, `flint → recursive`, `beam → reflection`.
4. **Name / key patterns** — `^gemma` → Google, `^(glm|zhipu)` → Zhipu AI, `^(kimi|moonshot)` → Moonshot AI, `^minimax` → MiniMax, `^(qwen|wan\d)` → Alibaba, `^deepseek` → DeepSeek, `^(nvidia|active-speaker-detection|magpie-tts|studiovoice|synthetic-video-detector)` → NVIDIA.
5. **Fallback** — no lab: the model is grouped as **Provider-specific** (`PS`), which is why the ledger says *38 labs & families* while 39 buckets exist including that fallback.

Lab display names live in `LAB_NAMES` (e.g. `alibaba → "Alibaba · Qwen"`, `zhipuai → "Zhipu AI · Z.ai"`, `bytedance-seed → "ByteDance Seed"`); tile initials come from `initialsOf(name)`, and tints are picked deterministically by hashing the lab key into an 8-colour palette (`LAB_TINTS`).

### Embedded schema

`SNAPSHOT` is deliberately compact: tuple arrays instead of objects, with the large bits (logos) fetched once at build time.

```js
SNAPSHOT = {
  updated: "2026-12-29",
  source: "https://models.dev/api.json?type=all",
  providers: {
    opencode: ["OpenCode", "https://opencode.ai/v2/docs/console/models/", 170, "data:image/svg+xml;..."]
    //          [name,      docs url,                                   catalog size, logo data URI]
  },
  entries: [
    ["opencode", "glm-5.3-flash-free", "GLM-5.3-Flash Free", "zhipuai/glm-5.3-flash",
     "Native multimodal GLM model for efficient coding and long-horizon agent tasks", "glm-flash-free",
     200000, 32000, "2026-08-26", "itv", "t", 63, "deprecated", ""]
  ]
}
```

**Provider tuple** `providers[id]` → `[0] name`, `[1] docs URL`, `[2] full catalog size`, `[3] logo data URI`. Only providers with at least one free endpoint appear.

**Entry tuple** `entries[i]` (14 fields):

| # | Field | From models.dev | Notes |
| ---: | --- | --- | --- |
| 0 | `providerId` | provider key | e.g. `opencode` |
| 1 | `modelId` | model key | the provider's own API model ID |
| 2 | `name` | `name` | raw name (may include `(Free)` or a provider prefix) |
| 3 | `canonicalId` | `canonical_model_id` | `""` when absent |
| 4 | `description` | `description` | Markdown; cleaned at render |
| 5 | `family` | `family` | used for lab inference and the info grid |
| 6 | `context` | `limit.context` | `0` when unknown |
| 7 | `maxOutput` | `limit.output` | `0` when unknown |
| 8 | `releaseDate` | `release_date` | `YYYY-MM-DD` |
| 9 | `inputModalities` | `modalities.input` | packed string of `t`ext, `i`mage, `a`udio, `v`ideo, `p`df |
| 10 | `outputModalities` | `modalities.output` | same codes |
| 11 | `flags` | derived bitmask | `1` reasoning · `2` tool call · `4` attachment · `8` open weights · `16` structured output · `32` temperature (the UI reads 1, 2 and 8; the rest are preserved for future filters) |
| 12 | `status` | `status` | e.g. `"deprecated"`, `"beta"`, `""` |
| 13 | `type` | `type` | `image`, `video`, `transcription`, `speech`, `embedding`, `decision`, or `""` |

### Catalog builder

At parse time, `buildCatalog(SNAPSHOT)` performs three passes:

1. Unpack `providers` into objects with initials, deterministic tint, and free counters.
2. Unpack `entries`, attach each to a group by `key`, infer the lab, then derive group fields (name vote, description pick, max limits, OR'd flags, unioned modalities, A–Z offer order, provider list, search haystack). Finally sort groups by name and assign catalog numbers.
3. Fill each provider's free shelf (`models`, `freeCount`, `freeEndpoints`, aggregated flags/modalities, newest date, search haystack) and collect `freeProviders` (providers with ≥ 1 free model) and the named-lab count.

`stats = { models: 252, providers: 73, endpoints: 531, labs: 38 }` drives the ledger, the view-toggle counters, the footer, and the hero notes (`Biggest free shelf` = provider with most free models; `Most widely offered` = model with most providers).

### Search & filtering rules

- **Tokenize** on whitespace, lowercase; a query matches when **every** token is a substring of the item's search haystack (AND). Empty query matches everything.
- **Model haystack:** name, key, lab display name, family, description, provider names, and `modelId + raw name` for every offer.
- **Provider haystack:** name, ID, docs URL, and for every free model in its shelf: display name, key, lab name; plus every offer `modelId`.
- **Capability chips** (models): `flags & 2` Tools · `flags & 1` Reasoning · `mi` includes `i` Vision · `mi` or `mo` includes `a` Audio · `mi` or `mo` includes `v` Video · `flags & 8` Open weights.
- **Provider spotlight:** `state.provider` restricts model view to groups whose `provIds` include the ID, and provider view to that provider's card.
- **Sort comparators** and tie-breakers are in the [Sorting](#sorting) table.
- **Reset** clears the query, capability chip and provider spotlight; the chosen sort is left untouched. The header *Reset filters* button appears whenever a filter is active, and the empty state has its own *Clear all filters* button.
- **Rendering:** the grid is rebuilt with a single `innerHTML` write per state change. The entrance-animation class (`grid.classList.toggle('anim', animate)`) is switched on for the initial render and for view switches only — typing, chips, sort and picker changes re-render without replaying it.

### State, URL & history

```
state = { view: 'models'|'providers', q, provider, cap: 'all'|'tools'|…, sortModels, sortProviders }
```

- View switches use `history.pushState({ app: true, depth: 0 }, '', '#/models' | '#/providers')`.
- Opening a sheet pushes `{ app: true, depth: previousDepth + 1 }` with `#/model/…` or `#/provider/…`.
- **Closing** a sheet: if `history.state.depth > 0`, call `history.back()` (browser restores the previous entry); otherwise `history.replaceState` to the base view hash and re-apply the route. This is what makes a deep-linked sheet close to the list instead of leaving the site, while nested sheets unwind one level per Back.
- `popstate` and `hashchange` both call `applyRoute()`, so the toolbar, sheet, and `document.title` always follow the URL; unchanged hashes are ignored.
- View state (query, chip, sort, provider) is intentionally **not** serialized into the URL.

---

## 🔄 Refreshing the snapshot

Prices change weekly. The shipped file is a point-in-time snapshot; here is exactly how it was produced and how to make a new one.

### What the build did

1. **Fetch** `https://models.dev/api.json?type=all` (about 7.4 MB; 332 providers on 29 Dec 2026).
2. **Filter** each provider's `models` for `cost.input === 0 && cost.output === 0`, keeping the provider only if at least one model survives → 73 providers, 531 entries.
3. **Fetch logos** for those providers from `https://models.dev/logos/{id}.svg` (73/73 succeeded) and encode each SVG as a `data:image/svg+xml;…` URI.
4. **Pack** the compact tuple snapshot described in [Embedded schema](#embedded-schema), including logos in `providers[id][3]`.
5. **Embed** it as `const SNAPSHOT = …` in `index.html` together with the app CSS/JS, the embedded WOFF2 fonts, and the `updated` date. The ledger, toggle counts, chips, footer totals, hero notes, ticker and sheet copy are all computed from the snapshot at boot; the hand-maintained counts are the static fallbacks in the markup (ledger, toggle badges, footer, `<noscript>` banner), `<meta name="description">`, and the tables, badges and screenshots in this README.
6. **Verify** in a browser: ledger reads 252 / 73 / 531 / 38; cards, chips, picker, sorting, deep links, sheets, Esc/Back, and export all work; no horizontal overflow at 320–1920 px.

### Minimal refresh script

A tested starting point (Node 18+, built-in `fetch`). It writes a readable `snapshot.json`, not the packed tuple format; adapt the mapping if you want to re-embed into `index.html` directly.

```js
// refresh.mjs — run: node refresh.mjs
import { writeFileSync } from 'node:fs';

const SRC = 'https://models.dev/api.json?type=all';
const raw = await (await fetch(SRC)).json();

const providers = {};
const entries = [];
for (const [pid, p] of Object.entries(raw)) {
  for (const [mid, m] of Object.entries(p.models ?? {})) {
    const c = m.cost;
    if (!c || c.input !== 0 || c.output !== 0) continue; // free = $0 in AND $0 out
    providers[pid] ??= {
      name: p.name ?? pid,
      doc: p.doc ?? '',
      total: Object.keys(p.models ?? {}).length,
      // logo: data URI of https://models.dev/logos/<pid>.svg (optional)
    };
    entries.push({
      provider: pid,
      id: mid,
      key: m.canonical_model_id || mid, // grouping key
      name: m.name ?? mid,
      family: m.family ?? '',
      context: m.limit?.context ?? 0,
      maxOutput: m.limit?.output ?? 0,
      released: m.release_date ?? '',
      input: m.modalities?.input ?? [],
      output: m.modalities?.output ?? [],
      reasoning: Boolean(m.reasoning),
      tools: Boolean(m.tool_call),
      openWeights: Boolean(m.open_weights),
      status: m.status ?? '',
      type: m.type ?? '',
    });
  }
}

const snapshot = { updated: new Date().toISOString().slice(0, 10), source: SRC, providers, entries };
writeFileSync('snapshot.json', JSON.stringify(snapshot));
const models = new Set(entries.map((e) => e.key));
console.log(`${models.size} free models · ${Object.keys(providers).length} providers · ${entries.length} zero-priced endpoints`);
```

> [!NOTE]
> The embedded 29 Dec 2026 snapshot holds **252 free models · 73 providers · 531 zero-priced endpoints**. The live API drifts as providers add, re-price, or retire models: a run of this script on the same day, later, returned **252 models · 73 providers · 528 endpoints** (332 raw providers either way). The tables in this README always describe the **embedded** snapshot, not the live API.

### Refreshing without touching the app

If you only want a newer dataset for yourself: replace the `const SNAPSHOT = {…};` object in `index.html` with one in the same tuple format (`providers[id] = [name, doc, total, logoDataUri]`, `entries[i] = [providerId, modelId, name, canonicalId, description, family, context, maxOutput, releaseDate, inputModalities, outputModalities, flags, status, type]`, modalities as packed strings like `"ti"`). The app recomputes every count from that object — no other code changes are required, though static fallback text in the HTML (ledger defaults, `<title>`, meta description) will only match if you update it too.

---

## 🗂️ Project structure

```text
zerocost-free-ai-tokens/
├── index.html              ← the entire application (~600 KB, self-contained)
├── README.md               ← you are here
├── LICENSE                 ← MIT
└── docs/                   ← images used only by this README (not loaded by the app)
    ├── banner.svg          hand-built SVG banner in the ZEROCOST style
    ├── banner.jpg          screenshot: home / hero (1440×900)
    ├── models-view.jpg     screenshot: by-model grid with filter deck
    ├── providers-view.jpg  screenshot: by-provider shelves
    ├── model-detail.jpg    screenshot: GLM-5.3-Flash sheet (11 providers)
    ├── provider-sheet.jpg  screenshot: OpenCode sheet (60 free models)
    ├── provider-picker.jpg screenshot: provider spotlight popover
    ├── mobile-models.jpg   screenshot: 390×844 model cards
    ├── mobile-detail.jpg   screenshot: 390×844 model sheet
    └── mobile-providers.jpg screenshot: 390×844 provider cards
```

**Inside `index.html`** (top to bottom):

| Part | What it holds |
| --- | --- |
| `<head>` | charset, viewport, title, description, theme-color, inline SVG favicon, `<style id="fonts">` with 7 `@font-face` data URIs |
| `<style>` | design tokens, layout, ticker, hero + seal, ledger, deck (search, toggle, chips, picker, sort), cards, sheets, footer, toasts, responsive rules, reduced-motion rules |
| `<body>` | skip link, ticker, header, hero + aside notes, ledger, main (deck + results head + grid), footer, sheet root (backdrop, bar, body), toast |
| `<script>` | `const SNAPSHOT = {…}` then the app in two logical halves: data prep / helpers / lab inference / catalog / cards / Markdown export, then sheets / router / picker / events / clipboard / boot |

There is no bundler, no minifier, no framework, and no runtime dependency. View source is the source.

---

## 🎨 Customizing

### Theme tokens

All visual theming lives in the `:root` block at the top of `<style>`:

| Token | Default | Used for |
| --- | --- | --- |
| `--paper` | `#F1ECDF` | page background |
| `--paper-2` | `#F8F4E9` | subtle panels / inputs |
| `--card` | `#FCF9F1` | cards and sheets |
| `--ink` | `#14150F` | text, borders, shadows |
| `--ink-2` / `--ink-3` | `#4A4B40` / `#7E7F72` | secondary / tertiary text |
| `--lime` | `#C8F53F` | primary accent, highlight, seal, count badges |
| `--lime-soft` | `#E4FBA0` | soft highlight |
| `--flame` | `#FF5A2A` | focus rings, deprecated tags, alerts |
| `--sky` | `#BFE0FF` | cool accent (ledger dot, sky tags) |
| `--shadow` | `4px 4px 0 var(--ink)` | hard card shadow |
| `--serif` / `--sans` / `--mono` | Instrument Serif / Instrument Sans / IBM Plex Mono (+ system fallbacks) | typography |
| `--wrap` / `--pad` / `--ease` | `1320px` / `clamp(16px,3vw,40px)` / `cubic-bezier(.2,.7,.2,1)` | layout width, side padding, easing |

Changing `--paper`, `--ink`, `--lime`, `--flame`, and `--sky` re-themes the whole page, including the seal (which uses literal hex values inside its SVG — update those in the `.seal` markup if you want it fully re-coloured).

### Copy & content knobs

| You want to change | Look for |
| --- | --- |
| Lab display names, initials and tints | `LAB_NAMES`, `initialsOf()`, `LAB_TINTS` (and `PROV_TINTS` for providers) |
| Which prefixes/families map to which lab | `LAB_PREFIX_ALIAS`, `LAB_FAMILY`, and the regex list in `inferLab()` |
| Capability chips and their tests | `CAPS` (`{ id, label, test }`) — the chip counts update automatically |
| Sort options | `SORTS` (per view) plus the comparators in `filterGroups()` / `filterProviders()` |
| Ticker facts | The `facts` array in `boot()` |
| Hero notes and ledger | Computed in `boot()`; static defaults in the ledger markup |
| Result headings | `renderList()` (`free model(s)` / `provider(s)`, sort labels) |
| Toast messages and confirmations | `copyText()` and the click handlers in `wireEvents()` |
| Breakpoints | `@media (max-width:900px)`, `(max-width:760px)`, `(max-width:560px)` in the stylesheet |
| Export format | `exportMarkdown()` |

### Embedding elsewhere

Because it is a single file, `index.html` can be dropped into any folder, iframed, or renamed. If you embed it in an iframe, the deep-link hashes work normally inside the frame; `Copy link` copies the frame's URL. Nothing phones home.

---

## ♿ Accessibility & performance

**Accessibility checklist**

- [x] Landmarks, single `h1`, logical heading order, `lang="en"`
- [x] Skip link that moves focus to results
- [x] All interactions keyboard-reachable (cards, chips, toggle, sort, picker, sheets, copy buttons)
- [x] Visible `:focus-visible` rings; no focus traps outside open dialogs
- [x] Dialog semantics + focus trap + scroll lock + focus restoration for sheets
- [x] `aria-live` results and toast; `aria-busy` during renders
- [x] `aria-pressed` chips, `aria-selected` tabs, `aria-expanded` / `aria-haspopup` picker, `aria-label`s on icon-only and card controls
- [x] Meaningful `alt`/labels on every control; decorative icons `aria-hidden`
- [x] `prefers-reduced-motion` disables ticker, seal spin, stagger, count-up, and sheet slide
- [x] No horizontal overflow at 320, 390, 768, 1024, 1440, 1920 px (measured; `scrollWidth === innerWidth`)
- [x] Colour contrast: ink on paper/card, paper on ink, ink on lime; secondary text `--ink-2` on card passes for body copy

**Performance notes** (measured in headless Chrome 159 on the build machine at 1440 × 900; timings depend on the device)

| | |
| --- | --- |
| Building the HTML for 252 model cards (`modelCardHTML` × 252) | ~55 ms |
| Inserting that HTML into the grid and forcing layout | ~250–300 ms |
| One full model-grid render | ~386 KB of HTML · ~8,750 DOM nodes |
| Logos | 73 CSS rules + tiny spans; no `<img>` per tile |
| Search | 70 ms debounce; one rebuild per typing pause |
| First parse | Snapshot (~315 KB) + catalog build once at load; the grid renders once |
| Network after load | 0 requests; 0 third-party scripts; 0 cookies; 0 localStorage |

The page has no analytics, no fonts CDN, no remote images, and no external scripts.

---

## ⚠️ Known limitations

- **It's a snapshot.** Everything reflects models.dev's data on **29 Dec 2026**. Providers add, re-price, and retire free models constantly; a model listed here may already be paid, rate-limited, or gone. Always confirm in the provider docs linked from each sheet.
- **"Free" = $0 list price.** Rate limits, monthly quotas, card/phone verification, regional restrictions, coding-plan sign-ups, trial credits, and licence terms for generated output are not captured by models.dev's `cost` fields, so they are not captured here.
- **`deprecated` entries remain visible.** 51 model groups are marked deprecated in the source; they still appear (with a `Deprecated` tag) because their endpoints are $0 in the snapshot. Use the tag to avoid building on them.
- **Labs are inferred.** 38 named labs come from canonical prefixes, family maps, and name patterns; the remaining 50 groups fall into *Provider-specific*. Two models from the same company can land in different buckets if their IDs disagree (e.g. an unprefixed stealth name).
- **Source-data quirks are preserved.** Ten display names appear on two separate cards because their provider IDs aren't joined by a `canonical_model_id` upstream — "Gemma 4 26B A4B IT", "Gemma 4 31B IT", "GLM-5", "Kimi K2.5", "MiniMax-M2.5", "Qwen3.6 Plus", "DeepSeek V4.1 Flash", "Glyph Cluster", "ScaleDown: Toolcall" and "Span-01 Lite" (20 groups in all). Some descriptions are sparse or mismatched in the source (Kilo's `openrouter/auto`, named "Auto Router", carries an image-generation description), Kilo's `kilo-auto/free` carries a placeholder `1970-01-01` release date, **14 groups publish no context window** and **23 publish no max output** (both shown as `—`).
- **Aggregated specs can differ from an endpoint's specs.** A model's context/output on its card is the max across endpoints; one provider may serve the same model with a much smaller window. The sheet shows per-endpoint values for exactly this reason.
- **No filter state in the URL.** Sharing a link shares the view or sheet, not your search/chip/sort. Reloading resets filters.
- **Clipboard depends on the browser.** On `file://` or in sandboxed frames the async Clipboard API may be blocked; the app falls back to a hidden selection + `execCommand('copy')` and tells you if both fail.
- **Single light theme.** The warm-paper look is deliberate; there is no dark mode or print stylesheet yet.
- **Logos and fonts are frozen at snapshot time.** A provider's rebrand or new typeface won't show until the file is rebuilt. All marks belong to their owners (see [License & disclaimer](#-license--disclaimer)).
- **No IE / legacy browser support.** The code uses modern JavaScript (`?.`, `??`, `Array.flatMap`, `history.state`) and CSS (`:focus-visible`, custom properties, `backdrop-filter`, `clamp()`).

---

## 🤝 Contributing

Thanks for wanting to make the almanac better. A few ground rules keep it simple.

### Where does a fix belong?

| Issue | Best place |
| --- | --- |
| Wrong price, missing model, wrong context/modalities, stale provider entry | **Upstream at [models.dev](https://github.com/anomalyco/models.dev)** — this page only mirrors their snapshot; fix it there and it flows in on the next refresh |
| Model grouped under the wrong lab, wrong provider count, a grouping bug | **Here** — the inference/aggregation code lives in `index.html` |
| UI bug, broken keyboard flow, overflow, copy/export issue, README typo | **Here** |
| A provider missing from the app that *is* free on models.dev | Check whether its `cost.input` and `cost.output` are both `0` upstream; if yes, it's a refresh lag — mention it in an issue |

When reporting, include the route or model key (e.g. `#/model/zhipuai%2Fglm-5.3-flash`), what you expected, what happened, browser + viewport width, and whether you opened it from `file://`.

### Pull request rules

1. **Keep it one file.** `index.html` must stay self-contained: no frameworks, no bundlers, no npm runtime dependencies, no external stylesheets/scripts/fonts/images.
2. **No network at runtime.** Don't add fetches, analytics, pixels, or CDN links. Outbound links must stay ordinary `<a href>` navigations to models.dev or provider docs.
3. **Keep the UI honest.** Only list endpoints whose embedded `cost` is `$0 in` and `$0 out`; don't add paid models, referral links, or "sponsored" shelves.
4. **Match the house style.** Vanilla ES2020, single quotes, 2-space indentation, small top-level helpers, tokens for colours and type, CSS in the existing sections rather than inline styles (dynamic tints via `style="--tint:…"` are fine).
5. **If data changes**, update the static fallback numbers in the markup and `<noscript>` banner, `<meta name="description">`, and the tables, badges and screenshots in this README. (Ledger, chips, toggle counts, ticker, hero notes and footer totals are computed from the snapshot at boot.) Mention the new snapshot date in your PR.
6. **If UI changes**, refresh the affected screenshots in `docs/` (1440×900 desktop, 390×844 mobile) so the README doesn't lie.

### Checklist before opening a PR

- [ ] Ledger reads **252 / 73 / 531 / 38** (or the new snapshot's numbers) and the grid shows **252** model cards / **73** provider cards
- [ ] Search (`deepseek`, `gemma vision`), each capability chip, and the provider picker narrow results correctly; Reset restores everything
- [ ] Sorting works in both views; empty state appears for nonsense queries and its *Clear all filters* works
- [ ] Model sheet → provider shelf → model sheet nests correctly; **Back**, **Esc**, browser Back/Forward all return to the right place
- [ ] Deep links work cold: `#/models`, `#/providers`, `#/model/<key>`, `#/provider/<id>`, and a nonexistent ID shows the 404 sheet
- [ ] `/` focuses search, `Esc` closes picker → sheet → clears search in that order; `Tab` stays inside an open sheet
- [ ] Copy ID / Copy link / Copy list as Markdown work (or show the fallback toast when blocked)
- [ ] No horizontal scrollbar at 320, 390, 768, 1024, 1440, 1920 px; mobile controls remain reachable
- [ ] With `prefers-reduced-motion: reduce`, nothing animates and all content is visible
- [ ] Browser console has no errors; the only intentional URLs in the file are models.dev links
- [ ] README counts/screenshots updated if needed

### Ideas (not promises)

- Saved models / compare tray, persisted in `localStorage` (opt-in only — the default stays stateless)
- Price-change history between snapshots ("newly free", "no longer free")
- Extra chips for structured output, attachments, and temperature once they're useful
- CSV / JSON export next to Markdown
- A tiny optional refresh helper that rebuilds `index.html` from upstream — kept **out** of the shipped file so it stays offline

---

## ❓ FAQ

<details>
<summary><b>Is every model here really free?</b></summary>

Free as in **listed price**: models.dev records `cost.input = 0` and `cost.output = 0` per 1M tokens for at least one provider endpoint. That does not mean unlimited or unconditional — rate limits, quotas, verification, or plan requirements may apply. Each provider sheet links to its docs; check them before depending on a free tier.
</details>

<details>
<summary><b>How is this different from models.dev?</b></summary>

[models.dev](https://models.dev) is the open database this project reads from — all models, paid and free, with pricing, limits, and modalities. ZEROCOST is a **zero-price slice** of it, packaged as an offline, shareable page with two-way browsing (model ⇄ provider), endpoint-level IDs, filters, search, deep links, and Markdown export. If you need the full catalog or an API, use models.dev directly.
</details>

<details>
<summary><b>Why is model X missing, or why does it show a price elsewhere?</b></summary>

Either no provider lists a zero-priced endpoint for it in the 29 Dec 2026 snapshot (unpriced entries, missing `cost`, or only one side at $0 are excluded), or it was added/renamed after snapshot day. The 404 sheet ("Nothing free here.") appears when a model or provider ID isn't in the snapshot at all. Check the live API to confirm, and if it changed upstream, it will arrive with the next refresh.
</details>

<details>
<summary><b>Why does GLM-5.3-Flash say "free at 11 providers" but one of them didn't work for me?</b></summary>

Because the list reflects **list price**, not your account. A provider's endpoint might require a coding plan, be region-limited, be capacity-constrained, or have been re-priced since the snapshot. The sheet links each provider's docs and shows per-endpoint limits; the [limitations](#-known-limitations) spell out what isn't modelled.
</details>

<details>
<summary><b>What do "Tools", "Reasoning", "Vision", "Open weights", "Audio", "Video" mean?</b></summary>

They come from models.dev's flags and modality lists. **Tools** = function/tool calling; **Reasoning** = the model declares reasoning behaviour; **Vision** = it accepts images; **Audio** / **Video** = it accepts or produces audio/video; **Open weights** = weights are published. In the model view a capability is true if **any** free endpoint of that model has it; in the provider view, a provider matches a chip if **any** endpoint on its free shelf has it.
</details>

<details>
<summary><b>Why do 50 models say "Provider-specific"?</b></summary>

Their IDs carry no lab prefix (`lab/name`) and no recognizable family/name pattern, so there's nothing reliable to attribute them to. They are grouped under *Provider-specific* instead of guessing. See [Lab inference](#lab-inference) for the exact cascade.
</details>

<details>
<summary><b>Why 38 labs when there are 39 buckets?</b></summary>

The ledger counts **named** labs and families only (38). The 39th bucket, *Provider-specific*, is the "no lab found" fallback for 50 models and isn't counted as a lab.
</details>

<details>
<summary><b>Do I need internet, a server, or an API key to use the site?</b></summary>

No. `index.html` embeds the data, the logos, and the fonts; it works from `file://` with no network at all. You only need internet when you actually call a provider's API, follow a Docs link, or open models.dev itself.
</details>

<details>
<summary><b>Why is `index.html` 600 KB? Why one file?</b></summary>

Because it carries everything: the snapshot (~315 KB, including ~186 KB of SVG logo data URIs), the fonts (~203 KB of WOFF2 data), and the app (~94 KB of HTML, CSS and JS). One file means you can email it, drop it on a USB stick, host it anywhere, or archive it and know it will still render in five years — without a build tool or CDN.
</details>

<details>
<summary><b>Can I use it on my own site, or share it in a post?</b></summary>

Yes — code is MIT (see [LICENSE](LICENSE)). Keep the copyright notice, credit models.dev for the data, and don't imply the providers endorse you. If you republish the snapshot or screenshots, link back to this repo and to models.dev. Provider logos remain trademarks of their owners and shouldn't be reused as your own branding.
</details>

<details>
<summary><b>How do I update the data?</b></summary>

See [Refreshing the snapshot](#-refreshing-the-snapshot). The short version: fetch `api.json?type=all`, keep entries where both `cost.input` and `cost.output` are 0, embed in the same tuple format, update the quoted counts. The live API numbers can differ from the embedded snapshot (it returned 528 endpoints for the same 252 models / 73 providers during a check on the same day), which is exactly why the snapshot date is printed on the page.
</details>

<details>
<summary><b>Why does a model card show "—" for context?</b></summary>

None of its free endpoints publish a `limit.context` in the snapshot. 14 model groups are in that state; 23 groups publish no max output and show `—` there too.
</details>

### Browser support

Works in current Chrome, Edge, Firefox, and Safari (desktop and mobile), and any Chromium-based browser. Needs JavaScript, `history.pushState`, CSS custom properties, and ES2020 syntax. Not supported in Internet Explorer. When opened from `file://`, browsing, filtering, deep links, exports, and keyboard flows all work; the async clipboard may be restricted by the browser, in which case the fallback (or a toast) is used.

---

## 🙏 Acknowledgements

- **[models.dev](https://models.dev)** ([anomalyco/models.dev](https://github.com/anomalyco/models.dev), MIT) — the open AI model database this entire snapshot comes from: pricing, limits, modalities, canonical IDs, provider docs, and logos. Without that project there is nothing to slice.
- **The providers** listed here — for publishing models.dev metadata and for keeping free tiers alive (and for their logos, embedded for identification only).
- **Typefaces** — *Instrument Serif* and *Instrument Sans* by Instrument (via Google Fonts), and *IBM Plex Mono* by IBM (via Google Fonts), each under the SIL Open Font License 1.1. Latin-subset WOFF2 files are embedded for offline use.
- **README conventions** — modeled on the best of the genre: [public-apis](https://github.com/public-apis/public-apis) (centered header, scannable tables), [awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) and [sindresorhus/awesome](https://github.com/sindresorhus/awesome) (curated-list discipline, explicit scope), [awesome-free-llm-apis](https://github.com/mnfst/awesome-free-llm-apis) (banner + badges + provider breakdowns), and [awesome-free-ai-apis](https://github.com/RitOnchain/awesome-free-ai-apis) (stats banners, "pick your path" tables, honest disclaimers, FAQ).
- **Tools** — [shields.io](https://shields.io) for the badges in this README; Node.js and headless Chrome for building and QA.

---

## 📄 License & disclaimer

| Part | Terms |
| --- | --- |
| **Code, design, and README** (`index.html`, `docs/`, `README.md`) | **MIT** — see [LICENSE](LICENSE). Use it, fork it, remix it, ship it. |
| **Snapshot data** (`SNAPSHOT` inside `index.html`) | Derived from [models.dev](https://models.dev), which is [MIT-licensed](https://github.com/anomalyco/models.dev/blob/dev/LICENSE). Credit models.dev when reusing the data. |
| **Provider logos** | Trademarks and copyright of their respective providers; embedded unchanged for identification only. Their presence does not imply endorsement, partnership, or sponsorship. |
| **Typefaces** | SIL Open Font License 1.1 (Instrument Serif, Instrument Sans, IBM Plex Mono). |

**No warranty.** This project is an unofficial community index and is **not affiliated with, endorsed by, or sponsored by** models.dev, its maintainers, or any provider listed. Prices, model availability, limits, and free-tier terms change without notice; the data is provided "as is", without warranty of any kind. Always check the provider's own documentation and terms before relying on a free tier — and verify model licences and output-usage rights for your use case.

<sub>Found something stale or broken? The best fix for pricing data is upstream at models.dev; the best fix for anything about this page is a PR here.</sub>

<div align="center">

---

**ZEROCOST** · `zerocost-free-ai-tokens` · 252 free models · 73 providers · 531 zero-priced endpoints · 38 labs · snapshot 29 Dec 2026

<sub>Free models. Zero dollars. One file. — If this saved you a search, share it with someone who pays for tokens.</sub>

</div>
