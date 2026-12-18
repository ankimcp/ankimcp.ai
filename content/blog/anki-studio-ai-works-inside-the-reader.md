---
title: "Anki Studio: Your AI Now Works Inside the Reader With You"
description: "Your AI can now search your PDF, highlight what it finds, answer in the margin of your notes, and take notes and frame captures while you watch a video."
date: 2026-12-12
draft: false
author: "Anatoly"
author_link: "https://anatoly.dev"
keywords: ["anki pdf reader", "anki video player", "ai pdf annotations", "pdf to anki cards", "anki studio", "ankimcp release"]
categories: ["releases"]
tags: ["anki studio", "pdf reader", "video player"]
sitemap_priority: 0.7
---

When the PDF Reader and the Video Player [arrived in Anki Studio](/blog/anki-studio-pdf-reader-video-player/), your AI could look at what you had open. It could read the page, see your highlights, and make cards from them. But it couldn't touch anything. If you asked "where does the book talk about half-life?", it could tell you the page numbers, and you scrolled there yourself.

Now it can work in the reader with you. It can search, take you to a page, and leave its own highlights, notes, bookmarks, and captures next to yours.

## What's new

- **"Where does the book talk about this?"** Your AI can search the whole PDF and highlight what it finds. Ask it to mark every place a term comes up, and the highlights appear in your reader → [PDF Reader](/docs/anki-studio/pdf-reader/#working-with-your-ai)

- **"Explain this."** Select a passage with your mouse and ask. Your AI reads what you selected, so you don't paste it into the chat.

- **"Take me to chapter 5."** Your AI reads the PDF's table of contents and scrolls the reader to the page you ask for. In a video, it jumps to the moment you ask for. It only moves your view when you ask.

- **"I left a question in a note on page 31."** Your AI can answer it right there, as a reply under your note. Your own note stays as you wrote it.

- **"Bookmark what I should reread."** Your AI can add bookmarks and sticky notes of its own, and save a picture of a page, or of just the table or diagram on it, into your captures.

- **"Take notes while I watch."** Until now your AI could only look at your video. Now it can add a note at a moment, mark a line of the subtitles, bookmark a moment, and save a frame as a capture → [Video Player](/docs/anki-studio/video-player/#working-with-your-ai)

That's 17 new tools: 11 for the PDF Reader and 6 for the Video Player → [Studio tool reference](/docs/reference/studio/tools/)

Your AI can only change or delete what it made. Your own highlights, notes, bookmarks, and captures stay yours → [What your AI may change](/docs/reference/studio/tools/#what-your-ai-may-change)

Nothing changes in the plans. The same tools are there on Free, Plus, and Pro.

## What you need to do

1. **Remove the Studio connector in Claude or ChatGPT and add it again.** AI apps remember the tool list from when you first connected. Your current connection keeps working, it just won't show the new tools until you re-add it. The Studio MCP URL is `https://studio.ankimcp.ai/mcp`.
2. **Reload your dashboard tab** if you had a reader open before this update. An old tab doesn't know the new tools, and your AI will tell you to reload.

## Where to start

Open a PDF project in your [dashboard](https://web.ankimcp.ai), select a paragraph, and ask your AI to explain it. Then ask it to highlight the key sentence. New to the readers? Start with the [PDF Reader](/docs/anki-studio/pdf-reader/) or the [Video Player](/docs/anki-studio/video-player/).

---

*Disclaimer: "Anki" is a registered trademark of Ankitects Pty Ltd. AnkiMCP is an independent, community-built project and is **not** affiliated with, endorsed by, or sponsored by Ankitects. MCP is an open standard originated by Anthropic; AnkiMCP is likewise not affiliated with or endorsed by Anthropic.*
