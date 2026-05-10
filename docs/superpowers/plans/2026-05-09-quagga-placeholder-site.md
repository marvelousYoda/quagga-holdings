# Quagga Holdings LLC Placeholder Site — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a static four-file "Coming Soon" placeholder site for Quagga Holdings LLC with a dark minimal design, no frameworks, and no build step.

**Architecture:** A single `index.html` holds the entire page with all CSS in an inline `<style>` block. A separate `favicon.svg` is referenced via `<link>`. Two companion files (`robots.txt`, `README.md`) complete the project. No JavaScript, no dependencies.

**Tech Stack:** HTML5, CSS3, SVG — nothing else.

---

## File Map

| File | Action | Responsibility |
|---|---|---|
| `index.html` | Create | Full page: markup + all inline styles |
| `favicon.svg` | Create | SVG lettermark ("Q" on dark square) |
| `robots.txt` | Create | Allow all crawlers |
| `README.md` | Create | Project description and deploy instructions |

---

### Task 1: Create favicon.svg

**Files:**
- Create: `favicon.svg`

> No test framework applies to SVG files. Verification is visual — open the file in a browser and confirm the favicon renders correctly.

- [ ] **Step 1: Create favicon.svg**

Create `favicon.svg` at the project root with the following exact content:

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32">
  <rect width="32" height="32" fill="#0a0a0a"/>
  <text
    x="16"
    y="23"
    font-family="Georgia, serif"
    font-size="22"
    fill="#f0f0f0"
    text-anchor="middle"
  >Q</text>
</svg>
```

- [ ] **Step 2: Verify in browser**

Open `favicon.svg` directly in a browser (File → Open or drag into address bar).  
Expected: a near-black square with a white "Q" centered in it.

- [ ] **Step 3: Commit**

```bash
git add favicon.svg
git commit -m "feat: add SVG lettermark favicon"
```

---

### Task 2: Create robots.txt

**Files:**
- Create: `robots.txt`

- [ ] **Step 1: Create robots.txt**

Create `robots.txt` at the project root:

```
User-agent: *
Allow: /
```

- [ ] **Step 2: Verify**

Open the file and confirm it contains exactly those two lines with no trailing content.

- [ ] **Step 3: Commit**

```bash
git add robots.txt
git commit -m "feat: add robots.txt allowing all crawlers"
```

---

### Task 3: Create README.md

**Files:**
- Create: `README.md`

- [ ] **Step 1: Create README.md**

Create `README.md` at the project root:

```markdown
# Quagga Holdings LLC — Placeholder Site

A minimal "Coming Soon" placeholder page for Quagga Holdings LLC.

## Running Locally

Open `index.html` directly in any browser — no server or build step required.

## Deploying

Drop the folder contents onto any static host:

- **Vercel:** drag-and-drop the folder in the Vercel dashboard, or run `vercel deploy`
- **Netlify:** drag-and-drop the folder at app.netlify.com/drop
- **GitHub Pages:** push to a `gh-pages` branch or enable Pages in repository settings

## Files

| File | Purpose |
|---|---|
| `index.html` | Single-page placeholder (all CSS inline) |
| `favicon.svg` | SVG lettermark favicon |
| `robots.txt` | Crawler permissions |
| `README.md` | This file |
```

- [ ] **Step 2: Commit**

```bash
git add README.md
git commit -m "docs: add README with local and deploy instructions"
```

---

### Task 4: Create index.html

**Files:**
- Create: `index.html`

> No JS test framework applies. Verification steps are visual: open in a browser and confirm each design element against the spec.

- [ ] **Step 1: Create index.html**

Create `index.html` at the project root with the following exact content:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Quagga Holdings LLC</title>
  <link rel="icon" type="image/svg+xml" href="favicon.svg">
  <style>
    *, *::before, *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      background-color: #0a0a0a;
      color: #f0f0f0;
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
    }

    .container {
      text-align: center;
      padding: 2rem;
    }

    .company-name {
      font-family: Georgia, 'Times New Roman', serif;
      font-size: 3rem;
      font-weight: normal;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      color: #f0f0f0;
      margin-bottom: 0.75rem;
    }

    .tagline {
      font-size: 1rem;
      font-weight: 300;
      color: #888;
      margin-bottom: 2.5rem;
    }

    .rule {
      width: 100%;
      max-width: 320px;
      border: none;
      border-top: 1px solid #1e1e1e;
      margin: 0 auto 2.5rem;
    }

    .coming-soon {
      font-size: 0.75rem;
      letter-spacing: 0.25em;
      text-transform: uppercase;
      color: #555;
      margin-bottom: 1rem;
    }

    .contact {
      font-size: 0.85rem;
      color: #888;
    }

    .contact a {
      color: #888;
      text-decoration: none;
    }

    .contact a:hover {
      color: #c8a96e;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1 class="company-name">Quagga Holdings LLC</h1>
    <p class="tagline">Building enduring value.</p>
    <hr class="rule">
    <p class="coming-soon">Coming Soon</p>
    <p class="contact">
      <a href="mailto:contact@quaggaholdings.com">contact@quaggaholdings.com</a>
    </p>
  </div>
</body>
</html>
```

- [ ] **Step 2: Verify in browser — layout**

Open `index.html` in a browser (double-click or File → Open).  
Expected:
- Near-black (`#0a0a0a`) full-screen background
- Content centered both horizontally and vertically
- "QUAGGA HOLDINGS LLC" in large uppercase serif, letter-spaced
- "Building enduring value." in smaller muted sans-serif below it

- [ ] **Step 3: Verify in browser — rule and lower block**

Expected:
- A very subtle thin horizontal line below the tagline
- "COMING SOON" in small, very muted, wide-tracked uppercase below the rule
- `contact@quaggaholdings.com` as a muted link below that

- [ ] **Step 4: Verify favicon**

Check the browser tab — the "Q" lettermark favicon should appear.  
If the favicon does not show, hard-reload (Ctrl+Shift+R / Cmd+Shift+R).

- [ ] **Step 5: Verify email hover**

Hover over the email link.  
Expected: color transitions from `#888` to warm gold (`#c8a96e`).

- [ ] **Step 6: Verify responsive**

Resize the browser window to a narrow width (≤ 375px mobile).  
Expected: text wraps cleanly, nothing overflows, padding remains comfortable.

- [ ] **Step 7: Commit**

```bash
git add index.html
git commit -m "feat: add Coming Soon placeholder page with dark theme"
```

---

### Task 5: Final smoke-test and wrap-up

**Files:** (no changes — verification only)

- [ ] **Step 1: Confirm all four files are present**

Run:
```bash
ls -1
```
Expected output includes:
```
README.md
favicon.svg
index.html
robots.txt
```

- [ ] **Step 2: Open index.html fresh and check all elements**

Open a fresh browser tab, navigate to the file. Confirm:

| Element | Expected |
|---|---|
| Page background | Near-black, full screen |
| Company name | "QUAGGA HOLDINGS LLC", large, serif, uppercase |
| Tagline | "Building enduring value.", muted, smaller |
| Rule | Thin, barely visible, centered |
| Status label | "COMING SOON", very muted, tracked |
| Email | `contact@quaggaholdings.com`, muted; gold on hover |
| Favicon | "Q" lettermark in browser tab |
| No console errors | Check DevTools → Console |

- [ ] **Step 3: Check git log**

Run:
```bash
git log --oneline
```
Expected: four commits (favicon, robots, README, index.html) visible.
