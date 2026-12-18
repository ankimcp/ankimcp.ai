---
title: "Anki Studio Tool Reference: Every MCP Tool Your AI Can Call"
linkTitle: "Tools"
description: "All 77 MCP tools the Anki Studio server gives your AI, grouped by feature: knowledge maps, Media Library, sandbox, text to speech, PDF, EPUB and video readers."
keywords:
  - Anki Studio MCP tools
  - AnkiMCP Studio tool reference
  - Studio MCP tools list
  - pdf_reader tools
  - video_reader tools
  - epub_reader tools
  - sandbox tools
  - knowledge map tools
weight: 1
sitemap_priority: 0.7
---

**This page lists everything the Anki Studio MCP server offers your AI assistant: every tool it can call, grouped by feature.** You don't need to memorise any of it — your assistant discovers these automatically. This page is here for when you want to check exactly what exists.

{{< callout type="info" >}}
**This documents Anki Studio**, AnkiMCP's cloud side. The tools that work with the Anki on your computer — through the [AnkiMCP add-on](/docs/reference/addon/tools/) or the CLI — are separate lists, and nothing on this page describes them. See [Add-on vs CLI](/docs/concepts/add-on-vs-cli/) if you're unsure which you have.
{{< /callout >}}

## At a glance

| | Count |
|---|---|
| Tools | **77** |
| ...connection check | 1 |
| ...knowledge maps | 19 |
| ...Media Library | 3 |
| ...sandbox | 10 |
| ...text to speech | 3 |
| ...PDF Reader | 15 |
| ...Video Player | 11 |
| ...EPUB Reader | 15 |
| Resources | **0** |
| Prompts | **0** |

The server introduces itself to your AI client as `ankimcp-studio`, at `https://studio.ankimcp.ai/mcp`. Every tool is always available — there are no hidden or opt-in tools. Your account decides what the tools can see; it's never a parameter.

## What's new

- **A new reader for EPUB books**, with 15 `epub_reader_*` tools. See [EPUB Reader](#epub-reader).
- **17 new tools** for working inside what you have open: eleven `pdf_reader_*` tools for the [PDF Reader](#pdf-reader) and six `video_reader_*` tools for the [Video Player](#video-player). Your AI can now search, move your view, and add its own highlights, notes, bookmarks and captures.
- **Your AI can only change or delete what it made.** Everything it adds is marked as its own. Your highlights, notes, bookmarks and captures are off limits to it. See [What your AI may change](#what-your-ai-may-change).
- **`pdf_reader_list_annotations` and `video_reader_list_annotations` now say who made each item.** Items your AI made carry `origin: "api"`.
- **`pdf_reader_get_capture` and `video_reader_get_capture` now shrink a large image** so it fits in the reply. If it still doesn't fit, the reply says the image was left out instead of failing. The PDF one also returns the snippet that shows the capture on a Sandbox card.

Nothing was renamed or removed.

{{< callout type="warning" >}}
**To see the new tools, remove the Studio connector in Claude or ChatGPT and add it again.** Your existing connection keeps working, but it won't list the new tools until you do. See [Keeping the tool list fresh](#keeping-the-tool-list-fresh).
{{< /callout >}}

## Connection check

One tool to check that your AI is connected.

- **`ping`** — Health check. Optional `message`, which it echoes back. Returns the echo and your user ID. Changes nothing.

## Knowledge maps

Build and edit your learning roadmaps. See [Knowledge Roadmap](/docs/anki-studio/knowledge-roadmap/).

Limits that apply across these tools: a map or folder `title` is 1–200 characters, a node `label` up to 200, a `description` up to 2,000, and a node's `data` up to 8,192 characters. The only map type today is `"roadmap"`. **Free plan: 1 knowledge map.**

- **`knowledge_map_create`** — Create a map. Requires `type` (`"roadmap"`) and `title`; optional `folderId` to put it in a folder. Returns the new map, which starts with its root node. **Free plan: 1 map.**
- **`knowledge_map_list`** — List your maps. Returns a summary of each, without its nodes.
- **`knowledge_map_get`** — Get one map with all its nodes. Requires exactly one of `mapId` or `title`.
- **`knowledge_map_rename`** — Rename a map. Requires `mapId` and `title`. Returns the map.
- **`knowledge_map_delete`** — Delete a map. Requires `mapId`. Can't be undone.
- **`knowledge_map_create_folder`** — Create a folder for maps. Requires `title`. Returns the folder.
- **`knowledge_map_rename_folder`** — Rename a folder. Requires `folderId` and `title`. Returns the folder.
- **`knowledge_map_delete_folder`** — Delete a folder. Requires `folderId`. Only an empty folder can be deleted.
- **`knowledge_map_list_folders`** — List your folders.
- **`knowledge_map_move_to_folder`** — Move a map into a folder. Requires `mapId` and `folderId` (`null` takes it out of any folder). Returns the map's summary.
- **`knowledge_map_add_node`** — Add a node. Requires `mapId`, `parentId` and `kind`; optional `label`, `description` and `data`. Returns the map.
- **`knowledge_map_update_node`** — Change a node. Requires `mapId` and `nodeId`; optional `label`, `description`, `data`, and `dataMode` (`merge`, the default, or `replace`). Returns the map.
- **`knowledge_map_delete_node`** — Delete a node. Requires `mapId` and `nodeId`. Can't be undone. Returns the map.
- **`knowledge_map_move_node`** — Move a node under a different parent. Requires `mapId`, `nodeId` and `newParentId`. Returns the map.
- **`knowledge_map_set_node_metrics`** — Set a node's numbers by hand. Requires `mapId`, `nodeId`, and at least one of `progress` (0–100), `cardCount` or `dueCount` (0 or more). Returns the map.
- **`knowledge_map_group`** — Group two or more nodes. Requires `mapId` and `nodeIds` (at least 2); optional `edgeMode` (`merged` or `linked`). Returns the map.
- **`knowledge_map_ungroup`** — Undo a group. Requires `mapId` and `groupId`. Returns the map.
- **`knowledge_map_set_group_edge_mode`** — Change how a group's lines are drawn. Requires `mapId`, `groupId` and `edgeMode`. Returns the map.
- **`knowledge_map_sync_stats`** — Fill in the map's numbers from your real Anki. Requires `mapId`. **Reads your Anki**, so Anki must be running with the add-on. Overwrites the node numbers. Can take a while. Returns the map.

## Media Library

Look up and label your stored pictures, sounds, PDFs and subtitle files. See [Media Library](/docs/anki-studio/media-library/).

There are no tools to upload, delete, move or rename files — you do that in the dashboard.

- **`media_library_read_directory`** — List everything under a folder, subfolders included. Optional `path` (default `/`, the top). Returns each folder and file; for files, the size, type, tags, description and `mediaId`. Changes nothing. The description mentions PDFs and subtitle files alongside images and sounds.
- **`media_library_read_file`** — Get one file's details plus a fresh `viewUrl` that works for about 15 minutes. Requires `url_or_path` — a path, a bare `mediaId`, or a link the library gave out earlier (even an expired one). Optional `include_content` (default off): for an image or sound, your AI gets the file itself; for anything else, including PDFs and subtitles, it gets the details and a note saying why the file wasn't included. The description covers PDFs and subtitle files, and tells your AI never to paste a `viewUrl` into a card — it stops working when it expires. Use `<img src="ankimcp-media:<mediaId>">` or `[sound:ankimcp-media:<mediaId>]` instead.
- **`media_library_update_file`** — Change a file's tags or description. Requires `path`, plus at least one of `tags` (up to 30, each 1–32 characters) or `description` (up to 2,000 characters). **Writes to the library.**

## Sandbox

Draft cards and preview them before they reach Anki. See [Sandbox](/docs/anki-studio/sandbox/).

Limits: up to **20 cards** per sandbox. In the template, `noteTypeName` is 1–200 characters; `fieldNames` holds 1–50 names of up to 100 characters each; `css` and `js` are up to 256 KB each; `qfmt` and `afmt` (the front and back templates) up to 64 KB each. A card's `fields` are up to 128 KB in total.

Media Library files go in a card as `<img src="ankimcp-media:<mediaId>">` or `[sound:ankimcp-media:<mediaId>]` — in card fields only, not in the template or CSS.

- **`sandbox_get_session`** — Get the template, a short summary of every card, and the card count. Says so if there's no sandbox yet. Saves whatever you're typing in the dashboard editor first, so your AI sees your latest edits.
- **`sandbox_get_cards`** — Get full cards, either by `ids` (1–20) or by page with `offset` and `limit` (1–20) — not both. May return fewer cards than asked if they're large. Saves your open edits first, like `sandbox_get_session`. The description says a card that refers to Media Library files must be sent with `sandbox_push_card`, which copies those files into Anki.
- **`sandbox_set_template`** — Replace the whole template. Requires `noteTypeName`, `fieldNames`, `css`, `js`, `qfmt` and `afmt`; optional `createOnly`. This is the only way a sandbox is created. Existing cards are kept.
- **`sandbox_update_template`** — Change part of the template. Requires at least one of `noteTypeName`, `fieldNames`, `css`, `js`, `qfmt` or `afmt`. Fails if there's no sandbox yet.
- **`sandbox_patch_template`** — Find and replace inside one part of the template. Requires `field` (`css`, `js`, `qfmt` or `afmt`), `oldStr` and `newStr`. `oldStr` must match exactly once, and `newStr` must be different.
- **`sandbox_upsert_card`** — Create a card (leave out `id`) or replace a card's fields. Requires `fields`; optional `id`. Returns the card's `id`. The description explains how to show a Media Library file in a card, and that such a card must reach Anki through `sandbox_push_card`.
- **`sandbox_patch_card`** — Find and replace inside one field of one card. Requires `id`, `field`, `oldStr` and `newStr` (must be different). The description carries the same rule for Media Library files.
- **`sandbox_delete_card`** — Delete one card. Requires `id`. Can't be undone.
- **`sandbox_push_card`** — Add one sandbox card to your Anki as a note. Requires `cardId`, `deck_name` and `model_name`; optional `tags` and `allow_duplicate`. **Adds a note to your Anki** (the add-on, or your Hosted Anki) and returns Anki's reply. Before adding the note, it **copies every Media Library picture and sound the card refers to into Anki's media folder** and points the card at the copies. Only png, jpg, webp, gif, mp3 and wav files are copied. If any file is another type, is missing, or fails to copy, no note is added. Files already copied stay in Anki and are reused next time. No add-on update is needed for this.
- **`sandbox_clear_session`** — Delete the whole sandbox: template and all cards. Can't be undone. Safe to call when there's nothing to clear.

## Text to Speech

Turn text into spoken audio. See [Text to Speech](/docs/anki-studio/text-to-speech/).

Credits per month: **500 on Free, 10,000 on Plus, 30,000 on Pro.**

- **`tts_list_voices`** — List the available voices. Optional `locale` to narrow it down (for example, a language and its regional variants). Returns each voice's name, language, gender and speaking styles.
- **`tts_generate`** — Make an mp3 and save it. Requires `targetFolder` (`""` or `"/"` for the top of the library), `text` (1–5,000 characters), `locale` and `voice`. Optional `fileName` (1–128 characters), `style`, `rate` (−40 to 40) and `pitch` (−30 to 30). Returns the file's path, the credits charged, and your remaining credits. **Costs credits** — Chinese, Japanese and Korean characters count double. **Writes a file to your Media Library.**
- **`tts_get_quota`** — Check your credits: your plan, monthly limit, used this month, and what's left.

## PDF Reader

Read, search and annotate the PDF you have open. See [PDF Reader](/docs/anki-studio/pdf-reader/).

These tools work on the PDF open in the PDF Reader in your dashboard, in your browser. If nothing is open, they fail. You need a PDF project: **1 on Free, unlimited on Plus or Pro** (up to 100). Projects are created in the dashboard, not by your AI.

Limits on what your AI writes: a note, comment or reply is up to 2,000 characters, and so is a passage to mark.

**Read**

- **`pdf_reader_status`** — Describe the open PDF: the project, the file name, the current page and page count, the zoom, and the PDF's own details (title, author and so on).
- **`pdf_reader_get_page`** — Read one page. Requires `page` (1 or more). Optional `format`: `"text"` (the default), `"image"`, or `"pdf"` for a one-page PDF. Optional `annotations` (image only, default off) draws your highlights and markup on the picture.
- **`pdf_reader_list_annotations`** — List the highlights, notes, bookmarks, captures and other markup. Optional `pages` (from–to range), `types` (highlight, underline, strikeout, squiggly, ink, square, circle, freetext, note, bookmark, capture, other), `fields` to choose what comes back, `limit` (default 50, max 200) and `offset`. **Changed:** items your AI made carry `origin: "api"`, `textOrigin` says who wrote an item's current text, and a reply carries `replyTo`, the annotation it answers.
- **`pdf_reader_get_capture`** — Get the saved image of one capture, with its page, date, size and comment. Requires `id`. **Changed:** an image too large for the reply is sent smaller, and the reply says so. If even that doesn't fit, the reply comes without the image. It also returns the `<img src="ankimcp-media:<mediaId>">` snippet that shows the capture on a Sandbox card.
- **`pdf_reader_search`** — **New.** Find a word or phrase in the PDF. Requires `query` (up to 500 characters). Optional `caseSensitive` and `wholeWord` (both off by default), `page` to search one page only, `limit` (default 20, max 100) and `offset`. Matching ignores line breaks, hyphens, accents, quote style and, unless `caseSensitive` is on, upper and lower case — so "double-checked" also finds a word split across two lines, and "Meniere" finds "Ménière". Returns each hit with its page, the matched text, the words around it and where it sits on the page, plus the total count. A hit can be passed straight to `pdf_reader_add_markup` to highlight it. Lists the first 1,000 hits. Doesn't change what you see.
- **`pdf_reader_get_selection`** — **New.** Get the text you have selected with the mouse right now, and the pages it spans. No parameters. A very long selection is cut at about 100 KB. Says so when nothing is selected.
- **`pdf_reader_get_outline`** — **New.** Get the PDF's table of contents: each entry with its level and the page it points to. Optional `maxDepth` (1 means chapters only), `limit` (default 100, max 200) and `offset`. Says so when the PDF has no table of contents.

**Move your view**

- **`pdf_reader_go_to`** — **New.** Scroll the reader to a page, a region of a page, or an annotation. Requires exactly one of `page` (optionally with `rect`) or `annotationId`. **Moves what you see**, so your AI is told to use it only when you ask to be shown something. Changes no data.

**Write**

- **`pdf_reader_add_markup`** — **New.** Highlight, underline, strike out or squiggle a passage. Requires `kind` (`highlight`, `underline`, `strikeout` or `squiggly`) and exactly one of two ways to say what to mark: `quote`, the passage itself (whole words, all on one page), or `rects` with `page`, taken from a `pdf_reader_search` hit. With `quote`, optional `page`, `prefix`, `suffix` and `occurrence` pick one match when the passage appears more than once. Optional `comment`. If the passage appears more than once and none is picked, nothing is marked and the matches are listed. Scanned pages with no text can't be marked. You can undo it in the reader.
- **`pdf_reader_add_note`** — **New.** Put a sticky note on a page. Requires `page`, `x` and `y` (each 0–100, percent of the page from its top-left corner) and `text`. Works on scanned pages too. You can undo it in the reader.
- **`pdf_reader_add_bookmark`** — **New.** Bookmark a page. Requires `page`; optional `text` for a note shown with it.
- **`pdf_reader_create_capture`** — **New.** Save a picture of a page, or of one region of it, into the project's captures. Requires `page`. Optional `rect` (`x`, `y`, `w`, `h` in percent of the page; leave out for the whole page), `annotations` (default off) to draw your markup on the picture, and `comment`. **Writes an image to your Media Library**, so it uses your storage. Returns the capture's id, the snippet that shows it on a Sandbox card, and a preview.
- **`pdf_reader_reply`** — **New.** Add a reply in an annotation's comment thread. Requires `id` and `text`. **This is the one tool that touches your own annotations**: it can answer a question you left in a note. It adds a reply and changes nothing of yours. Bookmarks and captures have no thread. Your AI is told to use it only when you ask for an answer in the document.
- **`pdf_reader_set_text`** — **New.** Replace the text of something your AI made: a note's text, the note on a markup or bookmark, or a capture's comment. Requires `id` and `text` (empty removes the text). **Only works on items your AI made.**
- **`pdf_reader_delete_annotation`** — **New.** Delete an annotation or capture your AI made. Requires `id`. **Only works on items your AI made.** Deleting a highlight or note also deletes the replies in its thread, yours included; the reply says how many, and you can undo it in the reader. A deleted bookmark or capture can't be brought back, and a capture's image file is deleted with it.

## Video Player

Read and annotate the video you have open. See [Video Player](/docs/anki-studio/video-player/).

These tools work on the video project open in the Video Player in your dashboard, in your browser. The video file itself never leaves your computer, so until you open it in the player your AI can't get frames or subtitles, and it can't write anything — reading your bookmarks, drawings and captures still works. You need a video project: **1 on Free, unlimited on Plus or Pro** (up to 100). Projects are created in the dashboard, not by your AI.

Limits on what your AI writes: a note or comment is up to 2,000 characters, and so is a passage to mark.

**Read**

- **`video_reader_status`** — Describe the open project: the file, whether the video is loaded, and if it is, its length, current time, whether it's paused, speed and size. Also the subtitle file, if there is one.
- **`video_reader_get_frame`** — Get one frame as a picture: the current one, the one at `time` (seconds), or the one showing an annotation (`annotationId`) — `time` and `annotationId` can't be combined. With `annotationId`, optional `view` (`"crop"` or `"overlay"`). Without it, optional `annotations` draws your markup on the frame. **With `time` or `annotationId`, it briefly seeks your video there and back.**
- **`video_reader_get_subtitles`** — Get subtitle lines with their start and end times. Optional `time` (from–to range), `limit` (default 100, max 500) and `offset`.
- **`video_reader_list_annotations`** — List the bookmarks, spans, drawings, captures and other markup. Optional `time` (from–to range), `types` (bookmark, range, rect, freehand, text, arrow, ellipse, capture, other), `fields`, `limit` (default 50, max 200) and `offset`. **Changed:** items your AI made carry `origin: "api"`.
- **`video_reader_get_capture`** — Get the saved image of one capture, with its time, date, size and comment. Requires `id`. **Changed:** an image too large for the reply is sent smaller, and the reply says so. If even that doesn't fit, the reply comes without the image.

**Move your view**

- **`video_reader_seek`** — **New.** Move the playback position to a moment and leave it there. Requires `time` (seconds). **Moves what you see**, so your AI is told to use it only when you ask to be shown a moment. Changes no data.

**Write**

- **`video_reader_add_note`** — **New.** Add a note to a moment or a span of the video. Requires `start` (seconds) and `text`. Optional `end`; without it, the note covers the subtitle line at that moment (or the next one). You can undo it in the player.
- **`video_reader_add_markup`** — **New.** Mark a passage of the subtitles, the same span **Mark span** makes. Requires `quote`, the passage copied from the subtitles: whole words, and it may run across several lines. Optional `prefix`, `suffix` and `occurrence` to pick one match when the passage appears more than once, and `comment`. The mark covers whole subtitle lines. A video with no subtitles can't be marked. You can undo it in the player.
- **`video_reader_add_bookmark`** — **New.** Bookmark a moment. Requires `time` (seconds); optional `text` for a note shown with it. You can undo it in the player.
- **`video_reader_create_capture`** — **New.** Save a picture of a frame, or of one region of it, into the project's captures. Optional `time` (leave out for the frame on screen), `rect` (`x`, `y`, `w`, `h` in percent of the frame; leave out for the whole frame), `annotations` (default off) to draw your drawings on the picture, and `comment`. **With `time`, it briefly seeks your video there and back.** **Writes an image to your Media Library**, so it uses your storage. Returns the capture's id, the snippet that shows it on a Sandbox card, and a preview.
- **`video_reader_delete_annotation`** — **New.** Delete an annotation, bookmark or capture your AI made. Requires `id`. **Only works on items your AI made.** You can undo it in the player. A deleted capture's image file stays until you close the player, and is removed then unless you undid the deletion.

## EPUB Reader

Read, search and annotate the EPUB book you have open. See [EPUB Reader](/docs/anki-studio/epub-reader/).

**New.** These tools work on the book open in the EPUB Reader in your dashboard, in your browser. If nothing is open, they fail. You need an EPUB project: **1 on Free, unlimited on Plus or Pro** (up to 100). Projects are created in the dashboard, not by your AI.

A book has no page numbers, so these tools name a place in other ways: a `sectionIndex` (the book's sections in reading order, counted from 0), a `cfi` (an exact position that the tools hand out and your AI passes back unchanged), an `href` from the table of contents, or a `fraction` of the whole book from 0 to 1.

Limits on what your AI writes: a note or comment is up to 2,000 characters, and so is a passage to mark.

**Read**

- **`epub_reader_status`** — Describe the open book: the project, the file name, how many sections it has, where you are reading, and the book's own details (title, authors, language, publisher and so on). No parameters.
- **`epub_reader_get_toc`** — Get the table of contents: each entry with its level, the section it's in and its `href`. Optional `maxDepth` (1 means the top level only), `limit` (default 100, max 200) and `offset`. Says so when the book has none.
- **`epub_reader_get_text`** — Read the text of one section, or the text on your screen. Optional `sectionIndex` (leave out for what's on screen), `offset` and `maxBytes` (default 50,000). A long section comes in parts.
- **`epub_reader_search`** — Find a word or phrase in the book, or in one section. Requires `query`. Optional `sectionIndex`, `caseSensitive`, `wholeWord` and `diacriticSensitive` (all off by default, so case and accents are ignored), `limit` (default 20, max 100) and `offset`. Returns each hit with its `cfi`, its section and the words around it. Lists the first 1,000 hits. On a very large book one call can run out of time; the same call again carries on from where it stopped. Doesn't move your view, draws nothing in the book, and leaves your own search in the reader alone.
- **`epub_reader_get_selection`** — Get the text you have selected right now, with its `cfi`. No parameters. A very long selection is cut at about 100 KB. Says so when nothing is selected.
- **`epub_reader_list_annotations`** — List the marks, bookmarks and captures, in reading order. Optional `sections` (from–to range), `types` (highlight, underline, strikeout, squiggly, note, bookmark, capture, other), `fields`, `limit` (default 50, max 200) and `offset`. Items your AI made carry `origin: "api"`, and `textOrigin` says who wrote an item's current text.
- **`epub_reader_list_images`** — List the book's pictures, or one section's, each with its `cfi`, section, file, size and alt text. Optional `sectionIndex`, `limit` (default 50, max 200) and `offset`.
- **`epub_reader_get_image`** — Look at one of the book's pictures. Requires exactly one of `cfi` or `href`, both from `epub_reader_list_images`. Optional `maxSize` (longest edge in pixels, 16–16,384). Stores nothing.
- **`epub_reader_get_capture`** — Get the saved image of one capture, with where in the book it came from, its date, size and comment, and the snippet that shows it on a Sandbox card. Requires `id`. An image too large for the reply is sent smaller, or left out with a note.

**Move your view**

- **`epub_reader_go_to`** — Move the reader to a place in the book. Requires exactly one of `cfi`, `href`, `sectionIndex`, `fraction` or `annotationId`. **Moves what you see**, so your AI is told to use it only when you ask to be shown something. Changes no data. Sometimes the reader doesn't confirm the move in time; the reply then says it was asked for but not confirmed, and your AI can check with `epub_reader_status`.

**Write**

- **`epub_reader_add_markup`** — Highlight, underline, strike out, squiggle or note-mark a passage. Requires `kind` (`highlight`, `underline`, `strikeout`, `squiggly` or `note`) and exactly one of two ways to say what to mark: `cfi`, from a search hit or your selection, or `quote`, the passage itself (whole words, all in one section). With `quote`, optional `sectionIndex`, `prefix`, `suffix` and `occurrence` pick one match when the passage appears more than once. Optional `color` (`#rrggbb`) and `comment`. Your view doesn't move. You can undo it in the reader.
- **`epub_reader_add_bookmark`** — Bookmark a place. Optional `cfi` (leave out for the start of the text on your screen) and `text` for a note shown with it.
- **`epub_reader_create_capture`** — Save one of the book's pictures into the project's captures. Requires exactly one of `cfi` or `href`, both from `epub_reader_list_images`. Optional `maxSize` and `comment`. A capture is a picture that's in the book, not a screenshot: text and tables can't be captured. **Writes an image to your Media Library**, so it uses your storage. Returns the capture's id, the snippet that shows it on a Sandbox card, and a preview.
- **`epub_reader_set_text`** — Replace the note on a mark or bookmark your AI made, or the comment on its capture. Requires `id` and `text` (empty removes the text). **Only works on items your AI made.** You can undo it in the reader.
- **`epub_reader_delete_annotation`** — Delete a mark, bookmark or capture your AI made. Requires `id`. **Only works on items your AI made.** You can undo it in the reader. A deleted capture's image file stays until you close the reader, and is removed then unless you undid the deletion.

Compared with the PDF Reader tools: there's no `get_page` (a book has no pages — `get_text` reads a section), no `add_note` (a note is one of the `add_markup` kinds), and no `reply` (EPUB marks have no reply threads). EPUB adds `list_images` and `get_image`.

## What your AI may change

The same rules hold in the PDF Reader, the EPUB Reader and the Video Player:

- **Your AI can only change or delete what it made.** Everything it adds is marked `origin: "api"`. If it tries to change or delete one of your own highlights, notes, bookmarks or captures, the tool refuses and tells it: *"Annotation "…" was made by the user (no origin "api"); you may delete only what you created. Ask the user."*
- **In a PDF or an EPUB, your words on an AI-made item protect it.** If you type your own text onto something your AI made — the first comment on its highlight, a new comment on its capture, a new label on its bookmark — your AI can no longer change or delete that item. It's told the text is yours and to ask you. Clear the text, and it can again.
- **The one exception is `pdf_reader_reply`.** It can add a reply under your annotation. It adds, and never changes what you wrote.
- **Deleting an AI-made PDF highlight or note deletes its whole thread**, including replies you wrote there. Your AI is told this before it deletes, and the reply says how many went with it.
- **`pdf_reader_go_to`, `epub_reader_go_to` and `video_reader_seek` move what you see** and change nothing else. Your AI is told to use them only when you ask.
- **Everything happens in the document open in your browser.** Your AI can't open a project, and nothing is written while the reader is closed.

## What your AI sees when something is off

| Situation | What your AI gets |
|---|---|
| Free plan, already has a knowledge map, tries `knowledge_map_create` | `TIER_LIMIT_REACHED` |
| A reader tool, but the dashboard or the document isn't open | "No PDF, EPUB or video is open in the studio Reader. Open a PDF, EPUB or video project in the Reader page first." |
| A PDF tool while the PDF is still opening, or stuck on an error or a password prompt | "The studio Reader has a PDF project open, but its document is not loaded yet. A large document can take up to half a minute to open: try again shortly. If it is still not loaded then, ask the user what the Reader shows (an error, or a password prompt)." |
| An EPUB tool on a book the reader can't open (a fixed-layout book, or a file that isn't an EPUB) | Your AI is told the book could not be opened, not to retry, and to ask you what the reader shows. |
| A tool for one reader while another kind is open — for example a `pdf_reader_*` tool while a video is open | "The studio Reader has a video project open, which this tool does not read. Use the `video_reader_*` tools for it." |
| A frame, subtitles or any video write before the video file is opened in the player | `NO_MEDIA` — "The project is open but its video file is not loaded yet; ask the user to open the file in the Reader." |
| A reader result that's too big to send, even after shrinking images | `TOO_LARGE` |
| Your AI tries to change or delete a highlight, note, bookmark or capture that you made | "Annotation "…" was made by the user (no origin "api"); you may delete only what you created. Ask the user." |
| A new tool, but the reader tab was left open since before Studio was updated | "This studio Reader page is out of date for this tool (it was opened before the tool was added). Ask the user to reload the Reader page, then try again." Reload the dashboard tab. |
| A capture when your Media Library is full | "The user's media storage is full; ask them to free space or upgrade. Nothing was saved." |

## Keeping the tool list fresh

Claude, ChatGPT and other clients remember the tool list from when you added Studio. When Studio gains tools, they won't show up until you remove the Studio connector and add it again. Your existing connection keeps working in the meantime — nothing it already knows was removed or renamed.

---

*Disclaimer: "Anki" is a registered trademark of Ankitects Pty Ltd. AnkiMCP is an independent, community-built project and is **not** affiliated with, endorsed by, or sponsored by Ankitects. MCP is an open standard originated by Anthropic; AnkiMCP is likewise not affiliated with or endorsed by Anthropic.*
