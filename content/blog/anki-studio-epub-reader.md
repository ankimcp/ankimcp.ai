---
title: "Anki Studio: Read EPUB Books With Your AI"
description: "Anki Studio now has an EPUB Reader. Read an ebook in your dashboard, mark what matters, and let your AI search the book and turn it into Anki cards."
date: 2026-12-15
draft: false
author: "Anatoly"
author_link: "https://anatoly.dev"
keywords: ["anki epub reader", "epub to anki cards", "anki cards from ebook", "anki studio", "ankimcp release"]
categories: ["releases"]
tags: ["anki studio", "epub reader", "pdf reader"]
sitemap_priority: 0.7
---

Anki Studio could already open your PDFs and your lecture videos. But a lot of books don't come as PDFs. They come as EPUBs, and until now you had to convert them or copy the text out by hand.

Now there's an **EPUB Reader**. Open the book in your dashboard, read it there, and work through it with your AI.

## What's new

- **"My textbook is an EPUB, not a PDF."** Create an EPUB project, upload the book, and it opens in a full-screen reader. Change the text size and line spacing, and pick a page theme: Default, Light, Sepia, or Dark → [EPUB Reader](/docs/anki-studio/epub-reader/)

- **"I want to mark it up as I read."** Highlight, underline, add notes, and bookmark places. Save a diagram or a chart from the book as a capture.

- **"I stopped reading on my laptop."** Your place in each book is remembered and follows you to your other devices.

- **"Make cards from chapter 4."** Your AI reads the table of contents and the chapters, searches the whole book, and reads what you've selected. It can highlight what it finds, add bookmarks, and take you to a chapter when you ask.

Your AI gets 15 new tools for this → [Studio tool reference](/docs/reference/studio/tools/#epub-reader)

As in the PDF Reader, your AI can only change or delete what it made. Your own marks stay yours.

The Free plan includes 1 EPUB project. Any paid plan, Plus or Pro, removes that limit.

## Good to know

- Ordinary ebooks work. Fixed-layout books, like some comics and children's books, don't.
- An EPUB has no page numbers, so ask your AI for a chapter or a phrase, not a page.
- The reader is tested in Chrome and other Chromium browsers. Safari and mobile browsers haven't been tested yet.

## What you need to do

**Remove the Studio connector in Claude or ChatGPT and add it again.** AI apps remember the tool list from when you first connected. Your current connection keeps working, it just won't show the new tools until you re-add it. The Studio MCP URL is `https://studio.ankimcp.ai/mcp`.

## Where to start

Open your [dashboard](https://web.ankimcp.ai) and click **EPUB Reader** in the Studio group. Create a project, upload a book, and ask your AI to summarise the first chapter.

---

*Disclaimer: "Anki" is a registered trademark of Ankitects Pty Ltd. AnkiMCP is an independent, community-built project and is **not** affiliated with, endorsed by, or sponsored by Ankitects. MCP is an open standard originated by Anthropic; AnkiMCP is likewise not affiliated with or endorsed by Anthropic.*
