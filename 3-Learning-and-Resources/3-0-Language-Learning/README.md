# Language Learning — Français · 한국어 · 日本語

> **This project has moved to its own repository:**
> **[linsumaxwl/6.3.3-Language-Learning](https://github.com/linsumaxwl/6.3.3-Language-Learning)**
>
> All of its files and their commit history now live there. This folder only keeps this pointer.

| | |
| --- | --- |
| **Repository** | [github.com/linsumaxwl/6.3.3-Language-Learning](https://github.com/linsumaxwl/6.3.3-Language-Learning) (currently private, so the link opens only for people with access) |
| **Live site** | [evelyn-language-learning.vercel.app](https://evelyn-language-learning.vercel.app/) |
| **Moved on** | 20 December 2026 |

## What it is

One website for learning three languages, instead of three separate sites. Each
language follows the same structure, so a chapter in one has a counterpart in
the others.

| Language | Organised by | Covers |
| --- | --- | --- |
| 🇫🇷 French | CEFR | Alphabet and sounds, A1–A2 grammar, reading and dialogue |
| 🇰🇷 Korean | TOPIK | Hangul, TOPIK I and II grammar, vocabulary, reading and listening |
| 🇯🇵 Japanese | JLPT | Hiragana, katakana and kanji, N5–N3 grammar, vocabulary, reading |

The shared sections are About, Foundations, Vocabulary, Grammar, Reading,
Listening, Culture & Media, and Journal. Some pages are still placeholders.
The site has an English / 中文 switch for translations and explanations.

## How it is built

A static site with no build step: `index.html` loads Markdown pages from
`source/` and renders them in the browser, and `content.js` holds the table of
contents. It is hosted on Vercel.

Instructions for adding pages, writing content and running the site locally are
in the README of the [new repository](https://github.com/linsumaxwl/6.3.3-Language-Learning).
