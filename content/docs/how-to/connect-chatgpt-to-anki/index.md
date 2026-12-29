---
title: "How to Connect ChatGPT to Anki"
linkTitle: "Connect ChatGPT to Anki"
description: "Connect ChatGPT to Anki with the Flashcards for Anki plugin and the AnkiMCP add-on, so ChatGPT can read your decks and build cards. No Node.js needed."
keywords:
  - chatgpt anki
  - chatgpt anki plugin
  - flashcards for anki
  - connect chatgpt to anki
  - anki chatgpt
  - chatgpt anki flashcards
  - anki ai remote access
  - anki mcp tunnel
weight: 2
sitemap_priority: 0.8
aliases:
  - /docs/installation/web/
---

**Connect ChatGPT to Anki with the Flashcards for Anki plugin, so ChatGPT can read your decks and build cards from your browser.**

{{< course-video "b2p" >}}

ChatGPT runs in the cloud, so it can't see Anki on your computer. The AnkiMCP **add-on** fixes this. It runs inside Anki and, with one click, opens a secure tunnel that ChatGPT can reach. You turn on the tunnel, sign in once, and add **Flashcards for Anki**, AnkiMCP's plugin in ChatGPT's plugin directory.

## What you need

- A **ChatGPT account**. The plugin was tested on the Go plan.
- **Anki 25.07 or later**, open on your computer. Get it from [apps.ankiweb.net](https://apps.ankiweb.net/).
- The **AnkiMCP add-on** for Anki, code `124672614`. You'll install it below.
- An **AnkiMCP account**. The tunnel has a [free tier and a paid tier](/pricing/). You sign in the first time you connect it.

**Time:** about 5 minutes.

{{< callout type="info" >}}
**Using Hosted Anki?** Your Anki already runs in our cloud with the add-on installed, so skip steps 1 and 2 and go straight to [step 3](#step-3-add-the-plugin-in-chatgpt). See [Hosted Anki](/docs/hosted-anki/).
{{< /callout >}}

## Why a tunnel?

ChatGPT runs on a remote server, not on your machine. It has no way to reach `localhost`, where Anki lives. The add-on's tunnel relays messages between ChatGPT and your local Anki over a secure, signed-in connection. Your cards never leave your control, and the link is private to your account.

## Step 1: Install the AnkiMCP add-on

The add-on starts a small server inside Anki. It launches on its own every time you open Anki.

1. Open Anki.
2. Go to **Tools → Add-ons → Get Add-ons...**
3. Enter this code: `124672614`
4. Click **OK**, then restart Anki.

<img src="install-ankimcp-addon.png" width="582" alt="Anki's Install Add-on dialog with the AnkiMCP add-on code 124672614 entered in the Code field." />

## Step 2: Connect the tunnel and sign in

Now turn on the tunnel so ChatGPT can reach your Anki.

1. Go to **Tools → AnkiMCP Server Settings...**
2. Click **Connect Tunnel**.
3. A login dialog shows a one-time code. Click **Open Browser** and enter that code on the page that opens.
4. Approve the sign-in. The add-on saves your login, so you won't repeat this each time.

<img src="ankimcp-login-code.png" width="427" alt="Login to AnkiMCP dialog showing a one-time code, an Open Browser button, and a waiting-for-authorization status." />

## Step 3: Add the plugin in ChatGPT

Open [chatgpt.com](https://chatgpt.com) in your browser.

1. In the left sidebar, click **Plugins**.

<img src="chatgpt-sidebar-plugins.png" width="740" alt="ChatGPT's left sidebar with New chat, Scheduled, Library, Plugins, and Explore. Plugins is the fourth item." />

2. Search for **Flashcards for Anki** and open it. The right one says **By AnkiMCP.ai** under its name.
3. Click **Connect**. AnkiMCP's sign-in opens in a new tab.
4. AnkiMCP asks you to **Grant Access to ChatGPT**. Sign in with the same account you used in step 2, then click **Yes**.

<img src="ankimcp-grant-access-chatgpt.png" width="565" alt="AnkiMCP's Grant Access to ChatGPT page listing Offline Access, Access your Anki via the AnkiMCP tunnel (MCP), Email address, User roles, and User profile, with Yes and No buttons." />

5. Back in ChatGPT, the plugin's page now says **Flashcards for Anki connected**. Click **Try in chat** to start a conversation with it.

<img src="chatgpt-flashcards-for-anki-plugin.png" width="582" alt="The Flashcards for Anki plugin page in ChatGPT: the name with By AnkiMCP.ai under it, Settings and Try in chat buttons, and three example prompts such as Show me my Anki decks and how many cards are due." />

## Check it worked

Keep Anki open, then start a chat and type `@`, pick **Flashcards for Anki** from the list, and ask: **"Show me my Anki decks and how many cards are due."**

If it names your real decks and card counts, the connection works. You can now ask it to make cards, search your collection, or review with you. Mentioning the plugin with `@` tells ChatGPT to use it for that message; after the first time, it usually picks the plugin on its own whenever you talk about Anki.

## Fix common problems

**ChatGPT can't connect.**
Make sure Anki is open and the tunnel shows as connected in **Tools → AnkiMCP Server Settings...**. The tunnel only relays while Anki is running. Reconnect the tunnel if needed.

**ChatGPT connects but sees no decks.**
Anki itself may be closed. Open Anki and confirm the tunnel is connected in **Tools → AnkiMCP Server Settings...**.

**Sign-in didn't open my browser.**
The login dialog shows a backup link and code. Open the link and enter the code to approve.

## Common questions

**Do I have to pay?**
The add-on is free. The tunnel has a free tier to get started and a paid tier for higher limits — see [pricing](/pricing/).

**I already added AnkiMCP by hand. Do I need the plugin?**
No. Both reach the same Anki with the same tools. If you add the plugin too, remove the one you made by hand, so ChatGPT doesn't get two copies of the same tools.

## Set it up by hand, without the plugin

You can also add the tunnel to ChatGPT yourself as an MCP app. Use this if you can't find the plugin in your ChatGPT, for example in a workspace that limits which plugins you can add. You get the same tools either way.

This path needs ChatGPT's **Developer mode**. It was tested on Plus; for which plans include MCP apps, see OpenAI's [Developer mode and MCP apps page](https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt).

Do steps 1 and 2 above first. This video shows the whole setup by hand:

{{< course-video "b2" >}}

### Copy the tunnel URL

The tunnel address is the same for everyone:

```text
https://tunnel.ankimcp.ai/mcp
```

It's safe to share, because it only works after you sign in — requests reach your Anki only when the AI app is signed in with **your** account. Copy that URL. You'll paste it into ChatGPT next.

<img src="tunnel-connected.png" width="449" alt="AnkiMCP Server Settings with the Cloud Tunnel connected, showing the signed-in account and the permanent tunnel URL https://tunnel.ankimcp.ai/mcp with a Copy button." />

### Add the tunnel to ChatGPT

Open [chatgpt.com](https://chatgpt.com) in your browser and add the tunnel as an MCP app.

1. In the left sidebar, click **Plugins**.
2. On the **Plugins** page, click **Add** in the top-right corner, then choose **Create MCP App**. If you don't see **Create MCP App**, turn on **Developer mode** under **Settings → Security and login** first.

<img src="chatgpt-add-create-mcp-app.png" width="740" alt="ChatGPT's Plugins page with the Add menu open in the top-right corner, showing Create plugin, Upload plugin archive, and Create MCP App." />

3. The **Create MCP App** dialog opens. Fill it in:
   - **Name**: something like `AnkiMCP.ai`. The icon and description are optional.
   - **Connection**: keep **Server URL** selected and paste your tunnel URL. Ignore the **Tunnel** option — that's ChatGPT's own feature, not the AnkiMCP tunnel.
   - **Authentication**: leave it on **OAuth**. Don't open **Advanced OAuth settings**; ChatGPT reads the right settings from the URL.
   - Check **I understand and want to continue** to accept ChatGPT's custom-MCP risk notice, then click **Create**.

<img src="chatgpt-create-mcp-app.png" width="609" alt="ChatGPT's Create MCP App dialog with an Elevated risk badge: Name and Description fields, Connection set to Server URL, Authentication set to OAuth, an Advanced OAuth settings row, the I understand and want to continue checkbox, and Cancel and Create buttons." />

4. ChatGPT shows a **Connect AnkiMCP.ai** screen that explains permissions. Click **Continue to AnkiMCP.ai**.

<img src="chatgpt-connect-ankimcp.png" width="492" alt="ChatGPT's Connect AnkiMCP.ai dialog listing Permissions always respected, You're in control, and Connectors may introduce risk, with a Continue to AnkiMCP.ai button." />

5. AnkiMCP opens and asks you to **Grant Access to ChatGPT**. Sign in if prompted, then click **Yes**.

<img src="ankimcp-grant-access-chatgpt.png" width="565" alt="AnkiMCP's Grant Access to ChatGPT page listing Offline Access, Access your Anki via the AnkiMCP tunnel (MCP), Email address, User roles, and User profile, with Yes and No buttons." />

6. Back in ChatGPT, AnkiMCP.ai now shows under **Installed** on the Plugins page. Click it to open its details, where a **Try in chat** button starts a conversation with the plugin ready to use.

<img src="chatgpt-plugins-installed.png" width="430" alt="ChatGPT's Plugins page with AnkiMCP.ai shown under Installed." />

<img src="chatgpt-plugin-try-in-chat.png" width="740" alt="The AnkiMCP.ai plugin details page in ChatGPT, showing one app named AnkiMCP.ai and a Try in chat button." />

To check it, start a chat and type `@`, pick **AnkiMCP.ai** from the list, and ask: **"fetch anki decks"**.

<img src="chatgpt-fetch-anki-decks.png" width="682" alt="A ChatGPT conversation: the user message @AnkiMCP.ai fetch anki decks, and ChatGPT replying that it can access the Anki collection through AnkiMCP.ai and listing 42 decks with 34,589 cards." />

## Next steps

- New to local vs. remote? Read [Remote vs local access](/docs/concepts/remote-vs-local/) to choose the right path.
- Want better cards? Try these [AI prompts for Anki](/docs/how-to/anki-ai-prompts/).
- Comparing approaches? See how the [Anki AI options](/docs/concepts/anki-ai/) stack up, from card generators to add-ons.

---

*Disclaimer: "Anki" is a registered trademark of Ankitects Pty Ltd. AnkiMCP is an independent, community-built project and is **not** affiliated with, endorsed by, or sponsored by Ankitects. MCP is an open standard originated by Anthropic; AnkiMCP is likewise not affiliated with or endorsed by Anthropic.*
