# 📘 JavaScript Complete Guide

A self-contained, single-file interactive learning platform covering all core JavaScript concepts — from fundamentals to advanced patterns.

![JavaScript Complete Guide Screenshot](./screenshot.png)

---

## ✨ Features

- **8 Comprehensive Modules** — 35+ topics spanning the full JavaScript landscape
- **Built-in JS Playground** — Live code editor with instant output console on the right panel
- **Interactive Q&A** — Collapsible interview-style Q&A for each topic
- **Progress Tracking** — Track completed topics with a visual progress bar (persisted via `localStorage`)
- **Quick Snippets** — One-click code snippets for common JS gotchas (`typeof null`, float bug, falsy values, Promises, etc.)
- **"Run in Playground" button** — Load any topic's code example directly into the editor
- **Dark theme UI** — Professional dark theme with color-coded syntax and module badges

---

## 📚 Modules

| # | Module | Topics |
|---|--------|--------|
| 1 | Foundations | Variables & Data Types, Type Coercion, Conditionals & Loops, Functions, Scope & Hoisting |
| 2 | Core Concepts | Closures, `this` Keyword, Prototypes & Inheritance, ES6+ Features, Destructuring & Spread |
| 3 | Data Structures | Arrays, Objects, Map & Set, Iterators & Generators |
| 4 | Async JavaScript | Callbacks, Promises, Async/Await, Fetch API, Event Loop |
| 5 | Advanced Concepts | Error Handling, Modules, Regular Expressions, Proxy & Reflect |
| 6 | Browser & DOM | DOM Manipulation, Events, Storage APIs, Web APIs |
| 7 | Patterns & Best Practices | Design Patterns, Functional Programming, Performance, Security |
| 8 | Testing & Tooling | Unit Testing, Debugging, Build Tools, TypeScript Intro |

---

## 🚀 Getting Started

No build step or dependencies required. It's a single HTML file.

### Using XAMPP (local)

1. Place `JavaScript_Complete_Guide.html` in your XAMPP `htdocs` folder (e.g. `htdocs/js_playground/`).
2. Start Apache via the XAMPP Control Panel.
3. Open your browser and navigate to:
   ```
   http://localhost/js_playground/JavaScript_Complete_Guide.html
   ```

### Direct file open

Simply double-click `JavaScript_Complete_Guide.html` to open it directly in any modern browser (Chrome, Firefox, Edge).

---

## 🛠️ Tech Stack

| Technology | Usage |
|------------|-------|
| HTML5 | Structure & layout |
| Vanilla CSS | Styling, animations, dark theme |
| Vanilla JavaScript | All interactivity, playground engine, progress tracking |
| Google Fonts (DM Sans) | Typography |

---

## 📐 Layout

```
┌─────────────┬──────────────────────────┬──────────────────┐
│   Sidebar   │     Content Panel        │   JS Playground  │
│  (Modules & │  (Lesson content, code   │  (Live editor +  │
│   Topics)   │   examples, Q&A)         │   output)        │
└─────────────┴──────────────────────────┴──────────────────┘
```

---

## 💡 How to Use

1. **Browse topics** in the left sidebar — modules are collapsible.
2. **Read the lesson** in the center panel — includes tables, callouts, and code examples.
3. **Click "Run in Playground"** on any code block to load it into the editor.
4. **Write and run your own code** in the right-side playground (`Ctrl+Enter` or click ▶ Run).
5. **Expand Q&A** sections at the bottom of each topic to test your knowledge.
6. **Mark topics done** with the ✓ Done button — progress is saved automatically.

---

## 📁 Project Structure

```
js_playground/
├── JavaScript_Complete_Guide.html   # The entire application (single file)
├── screenshot.png                   # App screenshot
└── README.md                        # This file
```

---

## 📄 License

This project is for personal learning and educational use.
