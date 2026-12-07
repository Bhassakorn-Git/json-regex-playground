# JSON & Regex Interactive Playground

<a href="https://bhassakorn-git.github.io/json-regex-playground/"><img src="https://img.shields.io/badge/Live%20Demo-Open%20Playground-238636?style=for-the-badge" alt="Live Demo"></a>

**Language:** English | [ภาษาไทย (Thai)](README_th.md)

A lightweight, dark-mode developer utility built with **Vanilla JavaScript** and **Tailwind CSS** in a single self-contained HTML file. Designed for inspecting nested API JSON payloads, copying exact JSONPaths, and testing Regular Expressions with real-time token explanations.

## Features

### 1. JSON Tree & Path Explorer
- **Real-Time Validation:** Instant syntax checking with node count, byte size, and detailed error messages.
- **Interactive Collapsible Tree:** Expand or collapse objects and arrays, or filter keys and values in real time.
- **One-Click Path Copy:** Click any node in the tree to copy its exact dot/bracket path (e.g., `portfolio.holdings[0].symbol`).
- **Formatting Controls:** Prettify, minify, copy raw JSON, or load sample API data.

### 2. Regex Live Tester & Token Explainer
- **Live Match Highlighting:** Visualizes matches inline with alternating colors and lists captured groups (`$1`, `$2`, etc.).
- **Token-by-Token Explainer:** Automatically breaks down regex syntax (`\d`, `\w`, quantifiers, character classes, groups) into plain English descriptions.
- **Built-in Presets & Flags:** Includes quick presets for Email, Thai Phone Numbers, URLs, ISO Dates, and Hex Colors, plus `g`, `i`, and `m` flag toggles.

## Code Architecture

The JavaScript logic inside `json_regex_playground.html` is organized into 7 clear sections:
1. **Sample Data & Presets** (`SAMPLE_JSON`, `REGEX_PRESETS`)
2. **Application State & DOM References**
3. **UI Utilities** (`showToast`, `copyText`, `escapeHtml`)
4. **Tab Switcher** (`switchTab`)
5. **JSON Explorer Engine** (`countNodes`, `formatPathSegment`, `renderTreeNode`, `updateJsonView`)
6. **Regex Live Tester & Token Explainer** (`TOKEN_DICTIONARY`, `explainRegex`, `updateRegexView`)
7. **App Initialization**

## Project Structure

```text
json-regex-playground/
├── json_regex_playground.html   # Self-contained single-file web application
├── README.md                    # English documentation
└── README_TH.md                 # Thai documentation (เอกสารภาษาไทย)
```

## Getting Started

1. Clone or download this repository.
2. Open `json_regex_playground.html` directly in any modern web browser—no build step, Node.js, or backend server required.

## Tech Stack

- **HTML5 & Vanilla JavaScript (ES6+)**
- **Tailwind CSS** (via CDN)
- **GitHub-Dark UI Palette** (`#0d1117` / `#161b22` / `#58a6ff`)
