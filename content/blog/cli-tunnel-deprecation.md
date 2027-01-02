---
title: "The CLI Tunnel Is Deprecated: Use the Anki Add-on Instead"
description: "The --tunnel option in the AnkiMCP CLI is deprecated and will be removed in a later release. Here's why, who it affects, and how to switch to the Anki add-on."
date: 2027-01-02
author: "Anatoly"
author_link: "https://anatoly.dev"
keywords: ["ankimcp cli tunnel", "ankimcp --tunnel", "ankimcp cli deprecated", "ankimcp add-on tunnel", "anki mcp remote access"]
categories: ["announcements"]
tags: ["cli", "tunnel", "add-on"]
sitemap_priority: 0.6
---

I'm deprecating the tunnel in the AnkiMCP **CLI**, the one you start with `ankimcp --tunnel`. If you use it, please switch to the tunnel in the **Anki add-on**.

It still works today. The next CLI release will show a notice when you start it, and a later release will remove it.

**If you've never typed `ankimcp --tunnel`, nothing changes for you.** The tunnel in the add-on, Hosted Anki, and the Android app all stay as they are.

## Why

**Almost nobody uses it.** Nearly everyone who connects Claude or ChatGPT to Anki over the tunnel does it through the add-on.

**The ChatGPT plugin needs one consistent set of tools.** AnkiMCP is now [in ChatGPT's plugin directory](/blog/flashcards-for-anki-chatgpt-plugin/), and what your Anki offers ChatGPT has to match the tools I declared there. Those are the add-on's tools. The CLI has a different set, and some of the differences can't be fixed: the add-on runs inside Anki, while the CLI reaches it from outside through AnkiConnect. So with the CLI on the other end of the tunnel, ChatGPT can call a tool that isn't there.

## The CLI isn't going away

I'll keep actively maintaining the CLI for local connections: desktop apps, coding tools, and anything else that needs STDIO, the direct connection between two programs on the same computer. Only the tunnel is deprecated.

If you don't strictly need STDIO, I recommend the add-on for local use too. It's easier to install, needs no Node.js or AnkiConnect, and can do more with Anki. [Add-on vs CLI](/docs/concepts/add-on-vs-cli/) compares the two.

## How to switch

It takes about five minutes, and you keep the same AnkiMCP account. Your decks and cards aren't affected.

1. Stop the CLI tunnel: press **Ctrl+C** in its terminal window.
2. In Anki, go to **Tools → Add-ons → Get Add-ons...**, enter the code `124672614`, click **OK**, and restart Anki.
3. Go to **Tools → AnkiMCP Server Settings...** and click **Connect Tunnel**.
4. Sign in with the **same account** you used with the CLI.
5. Refresh the tools list in your AI app, because the add-on's tools have different names. [Here's how](/docs/how-to/troubleshooting/#your-ai-doesnt-see-the-new-tools-after-an-add-on-update).

From then on there's no terminal window to keep open. Anki just has to be running.

If you have saved prompts or scripts that call the CLI's tools by name, update them. The [add-on tool reference](/docs/reference/addon/tools/) has the full list.

## Missing something in the add-on?

If the CLI does something you rely on and the add-on doesn't, tell me before the tunnel is removed:

- start a thread on the [community forum](https://forum.ankimcp.ai/)
- open an issue in the [add-on repository](https://github.com/ankimcp/anki-mcp-server-addon/issues)
- write to [support@ankimcp.ai](mailto:support@ankimcp.ai)

Anatoly

---

*Anki® is a registered trademark of Ankitects Pty Ltd. AnkiMCP is an independent community project and is not affiliated with Ankitects.*
