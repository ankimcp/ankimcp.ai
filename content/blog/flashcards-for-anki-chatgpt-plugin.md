---
title: "Flashcards for Anki: AnkiMCP Is Now a ChatGPT Plugin"
description: "AnkiMCP is now in ChatGPT's plugin directory as Flashcards for Anki. Connect ChatGPT to your Anki decks in a few clicks, with no Developer mode and no URL to paste."
date: 2026-12-29
draft: false
author: "Anatoly"
author_link: "https://anatoly.dev"
keywords: ["chatgpt anki plugin", "flashcards for anki", "anki chatgpt", "connect chatgpt to anki", "ankimcp chatgpt"]
categories: ["announcements"]
tags: ["chatgpt", "plugin", "tunnel"]
sitemap_priority: 0.7
---

AnkiMCP is now in ChatGPT's plugin directory. The plugin is called **Flashcards for Anki**. OpenAI reviewed and approved it, and it went live today.

Until now, connecting ChatGPT to Anki meant turning on Developer mode, pasting a URL, and accepting a risk notice. With the plugin, you search for it, click **Connect**, and sign in.

{{< course-video "b2p" >}}

## How to add it

You still need the AnkiMCP add-on in Anki with the tunnel connected, or [Hosted Anki](/docs/hosted-anki/). Then, in ChatGPT:

1. Click **Plugins** in the left sidebar.
2. Search for **Flashcards for Anki** and open it.
3. Click **Connect** and sign in to your AnkiMCP account.
4. Click **Try in chat** and ask: **"Show me my Anki decks and how many cards are due."**

The full guide, with the add-on steps and fixes for common problems, is [Connect ChatGPT to Anki](/docs/how-to/connect-chatgpt-to-anki/).

## What changes for you

- **Why the name is different.** ChatGPT's directory rules don't allow "MCP" in a plugin's name, so the plugin is listed as Flashcards for Anki. It's the same AnkiMCP behind it, with the same account and the same tunnel.
- **No Developer mode.** You don't create an MCP app or paste the tunnel URL. The plugin was tested on ChatGPT's Go plan.
- **Same tools.** The plugin reaches the same Anki with the same tools as the setup by hand: make cards, search and edit notes, and review with you.
- **Tool updates arrive on their own.** OpenAI checks the plugin's tools about once a day. After an add-on release, new tools can take a day or so to show up in the plugin. There's nothing to refresh.

## If you already connected ChatGPT by hand

Your setup keeps working, and you don't have to switch.

If you add the plugin too, remove the app you made by hand. Otherwise ChatGPT gets two copies of the same tools.

The steps for the setup by hand are still in the guide, under [Set it up by hand, without the plugin](/docs/how-to/connect-chatgpt-to-anki/#set-it-up-by-hand-without-the-plugin). Use them if you can't find the plugin in your ChatGPT, for example in a workspace that limits which plugins you can add.

## Tell us how it goes

If the plugin doesn't show up in your ChatGPT, or something in it doesn't work, post on the [community forum](https://forum.ankimcp.ai/).

---

*Disclaimer: "Anki" is a registered trademark of Ankitects Pty Ltd. AnkiMCP is an independent, community-built project and is **not** affiliated with, endorsed by, or sponsored by Ankitects. ChatGPT is a trademark of OpenAI; a listing in ChatGPT's plugin directory does not mean that OpenAI endorses or sponsors AnkiMCP. MCP is an open standard originated by Anthropic; AnkiMCP is likewise not affiliated with or endorsed by Anthropic.*
