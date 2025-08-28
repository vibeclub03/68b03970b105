A tiny, no-build, static demo that showcases “Hello, World!” in seven languages. Cycle through, pick a language from a dropdown, use keyboard shortcuts, and toggle light/dark theme. Perfect as a minimal scaffold or starter.

## Purpose
- Demonstrate a simple, interactive static app with plain HTML/CSS/JS.
- Provide a ready-to-open demo without external dependencies or build tools.

## Features
- 7 languages: English, Español, Français, Deutsch, 日本語, العربية, हिन्दी
- Next/Prev buttons, Random selection, and dropdown picker
- Keyboard shortcuts: Left/Right to navigate, R for random, T for theme
- Light/Dark theme with preference saved to localStorage
- RTL support for Arabic, accessible live region for updates

## How to Run
- Download the files.
- Open index.html in any modern browser. That’s it.

## Project Structure
- index.html — Markup and app shell
- styles.css — Styling, themes, layout
- script.js — App logic and interactions
- FILES_PLAN.md — File map and descriptions

## Notes
- No external libraries or build tools required.
- Works fully offline.
```

FILES_PLAN.md
```
- README.md
  - Concise overview: purpose, features, how to run, structure.

- FILES_PLAN.md
  - This file. Markdown list describing the scaffold.

- index.html
  - Minimal semantic markup for the app.
  - Wires up styles.css and script.js without any build tools.

- styles.css
  - Global styles, color stripes background, light/dark theme.
  - Responsive layout, accessible contrast, button styles.

- script.js
  - Data for 7 languages with text and direction (LTR/RTL).
  - Rendering, event bindings, keyboard shortcuts.
  - Theme toggle + persistence, language persistence.
```

index.html
```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Hello World 7</title>
    <link rel="stylesheet" href="styles.css" />
    <script defer src="script.js"></script>
  </head>
  <body>
    <main class="app">
      <header class="app-header">
        <h1 class="app-title">Hello World 7</h1>
        <p class="tagline">Say hello in seven languages</p>
        <button id="themeToggle" class="btn ghost" aria-pressed="false" aria-label="Toggle theme">
          Toggle theme
        </button>
      </header>

      <section class="card">
        <div id="display" class="display" role="status" aria-live="polite"></div>

        <div class="meta">
          <span id="langName" class="lang-name"></span>
          <span id="counter" class="counter"></span>
        </div>

        <div class="controls">
          <button id="prevBtn" class="btn" type="button" aria-label="Previous language">◀ Prev</button>
          <select id="langSelect" aria-label="Select language"></select>
          <button id="nextBtn" class="btn" type="button" aria-label="Next language">Next ▶</button>
          <button id="randomBtn" class="btn ghost" type="button" aria-label="Random language">Random 🎲</button>
        </div>
      </section>

      <footer class="app-footer">
        <small>
          Tip: Use Left/Right arrows to navigate. Press R for random, T to toggle theme.
        </small>
      </footer>
    </main>
  </body>
</html>
```

styles.css
```
/* Hello World 7 - styles.css */
/* Reset-ish */
* { box-sizing: border-box; }
html, body { height: 100%; }
body {
  margin: 0;
  font-family: system-ui, -apple-system, Segoe UI, Roboto, Ubuntu, Cantarell, Noto Sans, Arial, "Apple Color Emoji", "Segoe UI Emoji";
  line-height: 1.4;
  color: var(--fg);
  background: var(--bg);
  transition: background 0.6s ease, color 0.2s ease;
}

/* Theme variables */
:root {
  /* Seven stripe colors */
  --c1: #ff6b6b; /* red */
  --c2: #ffa94d; /* orange */
  --c3: #ffd43b; /* yellow */
  --c4: #51cf66; /* green */
  --c5: #38d9a9; /* teal */
  --c6: #4dabf7; /* blue */
  --c7: #b197fc; /* purple */

  --surface: rgba(255, 255, 255, 0.72);
  --border: rgba(0,0,0,0.08);
  --fg: #111;
  --btn-fg: #111;
  --btn-bg: #fff;
  --btn-border: rgba(0,0,0,0.12);
  --btn-hover: rgba(0,0,0,0.06);

  --bg: repeating-linear-gradient(
    135deg,
    var(--c1) 0%,
    var(--c1) 7%,
    var(--c2) 7%,
    var(--c2) 14%,
    var(--c3) 14%,
    var(--c3) 21%,
    var(--c4) 21%,
    var(--c4) 28%,
    var(--c5) 28%,
    var(--c5) 35%,
    var(--c6) 35%,
    var(--c6) 42%,
    var(--c7) 42%,
    var(--c7) 49%
  );
}

body[data-theme="dark"] {
  --surface: rgba(17, 17, 17, 0.6);
  --border: rgba(255,255,255,0.12);
  --fg: #f2f2f2;
  --btn-fg: #f2f2f2;
  --btn-bg: rgba(255,255,255,0.08);
  --btn-border: rgba(255,255,255,0.16);
  --btn-hover: rgba(255,255,255,0.12);
}

/* Layout */
.app {
  min-height: 100%;
  display: grid;
  grid-template-rows: auto 1fr auto;
  gap: 1rem;
  align-items: start;
  padding: clamp(16px, 4vw, 32px);
}

.app-header, .app-footer {
  text-align: center;
  color: var(--fg);
  text-shadow: 0 1px 0 rgba(255,255,255,0.4);
}

.app-title {
  margin: 0 0 0.25rem 0;
  font-size: clamp(24px, 4vw, 36px);
}
.tagline {
  margin: 0 0 0.5rem 0;
  opacity: 0.9;
}

/* Card */
.card {
  max-width: 720px;
  width: 100%;
  margin: 0 auto;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 16px;
  box-shadow:
    0 10px 30px rgba(0,0,0,0.15),
    inset 0 1px 0 rgba(255,255,255,0.6);
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  padding: clamp(16px, 3vw, 24px);
}

/* Display */
.display {
  font-size: clamp(28px, 6vw, 44px);
  text-align: center;
  padding: 24px 12px;
  border-radius: 12px;
  background: rgba(255,255,255,0.5);
  border: 1px solid var(--border);
  color: var(--fg);
  min-height: 3em;
  display: grid;
  place-items: center;
  word-break: break-word;
}

body[data-theme="dark"] .display {
  background: rgba(0,0,0,0.25);
}

/* Meta row */
.meta {
  display: flex;
  justify-content: space-between;
  gap: 12px;
  margin: 10px 2px 8px;
  font-size: 0.95rem;
  opacity: 0.9;
}
.lang-name { font-weight: 600; }
.counter { font-variant-numeric: tabular-nums; }

/* Controls */
.controls {
  display: grid;
  grid-template-columns: 1fr auto 1fr auto;
  gap: 8px;
  align-items: center;
}
@media (max-width: 520px) {
  .controls {
    grid-template-columns: 1fr 1fr;
  }
}

.btn, select {
  font: inherit;
  padding: 10px 14px;
  border-radius: 10px;
  border: 1px solid var(--btn-border);
  color: var(--btn-fg);
  background: var(--btn-bg);
  cursor: pointer;
  transition: background 0.15s ease, transform 0.04s ease;
}
.btn:hover, select:hover { background: var(--btn-hover); }
.btn:active { transform: translateY(1px); }
.btn.ghost {
  background: transparent;
  border-style: dashed;
}

select {
  background-image: none;
}

/* Footer */
.app-footer small {
  display: inline-block;
  padding: 6px 10px;
  border-radius: 8px;
  background: rgba(255,255,255,0.45);
  border: 1px solid var(--border);
}
body[data-theme="dark"] .app-footer small {
  background: rgba(0,0,0,0.25);
}

/* Fun: subtle animated pan of stripes */
@keyframes pan {
  from { background-position: 0 0; }
  to   { background-position: 200px 100px; }
}
body {
  background-size: 400px 400px;
  animation: pan 24s linear infinite;
}
```

script.js
```
/* Hello World 7 - script.js */

(function () {
  const langs = [
    { code: "en", name: "English",   text: "Hello, World!", dir: "ltr" },
    { code: "es", name: "Español",   text: "¡Hola, Mundo!", dir: "ltr" },
    { code: "fr", name: "Français",  text: "Bonjour, le monde !", dir: "ltr" },
    { code: "de", name: "Deutsch",   text: "Hallo, Welt!", dir: "ltr" },
    { code: "ja", name: "日本語",        text: "こんにちは、世界！", dir: "ltr" },
    { code: "ar", name: "العربية",     text: "مرحباً يا عالم!", dir: "rtl" },
    { code: "hi", name: "हिन्दी",       text: "नमस्ते, दुनिया!", dir: "ltr" }
  ];

  // Elements
  const displayEl = document.getElementById("display");
  const langNameEl = document.getElementById("langName");
  const counterEl = document.getElementById("counter");
  const selectEl = document.getElementById("langSelect");
  const prevBtn = document.getElementById("prevBtn");
  const nextBtn = document.getElementById("nextBtn");
  const randomBtn = document.getElementById("randomBtn");
  const themeToggle = document.getElementById("themeToggle");

  // State
  const LS_LANG = "hello7_lang";
  const LS_THEME = "hello7_theme";
  let index = 0;

  // Init
  initTheme();
  populateSelect();
  restoreSelection();
  render();

  // Event bindings
  selectEl.addEventListener("change", () => {
    const code = selectEl.value;
    const idx = langs.findIndex(l => l.code === code);
    if (idx >= 0) {
      index = idx;
      persistSelection();
      render();
    }
  });

  prevBtn.addEventListener("click", () => {
    index = (index - 1 + langs.length) % langs.length;
    persistSelection();
    render();
  });

  nextBtn.addEventListener("click", () => {
    index = (index + 1) % langs.length;
    persistSelection();
    render();
  });

  randomBtn.addEventListener("click", () => {
    index = randomDifferentIndex(index, langs.length);
    persistSelection();
    render();
  });

  // Keyboard shortcuts
  window.addEventListener("keydown", (e) => {
    if (e.key === "ArrowLeft") {
      e.preventDefault();
      prevBtn.click();
    } else if (e.key === "ArrowRight") {
      e.preventDefault();
      nextBtn.click();
    } else if (e.key.toLowerCase() === "r") {
      e.preventDefault();
      randomBtn.click();
    } else if (e.key.toLowerCase() === "t") {
      e.preventDefault();
      themeToggle.click();
    }
  });

  // Theme toggle
  themeToggle.addEventListener("click", () => {
    const isDark = document.body.getAttribute("data-theme") === "dark";
    const next = isDark ? "light" : "dark";
    applyTheme(next);
    try { localStorage.setItem(LS_THEME, next); } catch {}
  });

  // Functions
  function render() {
    const item = langs[index];
    // Update display with proper text direction
    displayEl.setAttribute("dir", item.dir || "ltr");
    displayEl.textContent = item.text;

    // Update meta
    langNameEl.textContent = `${item.name} (${item.code})`;
    counterEl.textContent = `${index + 1} / ${langs.length}`;

    // Sync select
    if (selectEl.value !== item.code) {
      selectEl.value = item.code;
    }
  }

  function populateSelect() {
    const frag = document.createDocumentFragment();
    langs.forEach(l => {
      const opt = document.createElement("option");
      opt.value = l.code;
      opt.textContent = `${l.name} — ${l.text}`;
      frag.appendChild(opt);
    });
    selectEl.appendChild(frag);
  }

  function persistSelection() {
    try { localStorage.setItem(LS_LANG, langs[index].code); } catch {}
  }

  function restoreSelection() {
    try {
      const saved = localStorage.getItem(LS_LANG);
      const idx = langs.findIndex(l => l.code === saved);
      if (idx >= 0) index = idx;
    } catch {}
  }

  function randomDifferentIndex(current, length) {
    if (length <= 1) return current;
    let r = current;
    while (r === current) {
      r = Math.floor(Math.random() * length);
    }
    return r;
  }

  function initTheme() {
    // 1) use saved, else 2) prefer system, else 3) light
    let theme = "light";
    try {
      const saved = localStorage.getItem(LS_THEME);
      if (saved === "light" || saved === "dark") theme = saved;
      else if (window.matchMedia && window.matchMedia("(prefers-color-scheme: dark)").matches) theme = "dark";
    } catch {}
    applyTheme(theme);
  }

  function applyTheme(theme) {
    document.body.setAttribute("data-theme", theme === "dark" ? "dark" : "light");
    const pressed = theme === "dark";
    themeToggle.setAttribute("aria-pressed", String(pressed));
  }
})();
```
