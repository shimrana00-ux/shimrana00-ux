# Eleanor Ridge Design System V3 — Reusable Template

Use this as the standard for every calculator upgrade.

## Goals
- God-level dark quant UI
- Live results + insight line
- Reset + Copy
- Mobile-first
- Accessible (aria-live, focus rings, reduced motion)
- Viral README with Live Demo badge

## Required structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
  <title>[TOOL NAME] — Eleanor Ridge</title>
  <meta name="description" content="[One-line value prop]. Part of Eleanor Ridge — 200 free quantitative finance tools.">
  <meta name="theme-color" content="#050d0a">
  <meta name="color-scheme" content="dark">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <!-- V3 CSS tokens + components (copy from any upgraded tool) -->
</head>
<body>
  <main>
    <header>
      <div class="brand">Eleanor Ridge</div>
      <h1>[Tool Name]</h1>
      <p class="subtitle">[Clear one-sentence value]</p>
    </header>

    <section class="card">
      <!-- 2-column grid of inputs -->
      <div class="grid">...</div>

      <!-- Results: primary metric + insight -->
      <div class="results" role="status" aria-live="polite">...</div>

      <div class="actions">
        <button class="btn-reset">Reset inputs</button>
        <button class="btn-copy">Copy results</button>
      </div>

      <p class="disclaimer">For education only — not financial advice.</p>
    </section>

    <nav class="cross">
      <!-- 3–4 related tools + All 200 tools -->
    </nav>

    <footer>Free tool by Eleanor Ridge · Source · MIT</footer>
  </main>
  <!-- Live calc script with defaults, insight bands, copy -->
</body>
</html>
```

## README standard (viral)

```md
# [Tool Name]

**[One-line value prop]**

[![Live Demo](https://img.shields.io/badge/Live-Demo-16a34a?style=for-the-badge)](https://shimrana00-ux.github.io/[repo]/)
[![Free](https://img.shields.io/badge/Free-Forever-0b3d2e?style=for-the-badge)](...)
[![MIT](https://img.shields.io/badge/License-MIT-111827?style=for-the-badge)](LICENSE)

**[▶ Open the live tool](https://shimrana00-ux.github.io/[repo]/)**

## What it does
[Formula + plain English]

## Features
- Live calculation
- Insight line
- Reset + Copy
- Design System V3 UI

## Part of Eleanor Ridge
One of 200 free quantitative finance tools.
→ https://shimrana00-ux.github.io/fin/

## Disclaimer
For education only. Not financial advice.

## License
MIT
```

## Reference implementations (already live)
- https://shimrana00-ux.github.io/roic-calculator/
- https://shimrana00-ux.github.io/wacc-calculator/
- https://shimrana00-ux.github.io/sharpe-ratio-calculator/
- https://shimrana00-ux.github.io/dcf-valuation-calculator/
- https://shimrana00-ux.github.io/value-at-risk-estimator/
- https://shimrana00-ux.github.io/volatility-targeting/

Copy CSS + JS patterns from any of the above when upgrading a new tool.
