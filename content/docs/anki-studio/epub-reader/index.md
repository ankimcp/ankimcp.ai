---
title: "EPUB Reader: Turn Your Ebooks Into Anki Cards"
linkTitle: "EPUB Reader"
description: "Read and mark up EPUB books in Anki Studio, then ask your AI to search the book, highlight passages, and turn what you marked into Anki cards."
keywords:
  - anki epub reader
  - epub to anki cards
  - anki cards from ebook
  - ankimcp epub reader
  - ai flashcards from epub
  - anki ebook highlights
weight: 7
sitemap_priority: 0.7
draft: false
---

**The EPUB Reader lets you read an ebook in your dashboard and work through it with your AI.** You highlight, add notes, and bookmark as you read. Your AI reads the same book, finds passages for you, adds its own marks next to yours, and makes cards from them.

{{< course-video "d7" >}}

## The short version

Each book lives in an **EPUB project**: a folder in your [Media Library](/docs/anki-studio/media-library/) that holds the book and the pictures you save from it. You open the project, and the book opens in a full-screen reader.

While the reader is open, your AI can work in it with you through the Studio tools. It can see where you are in the book, read any chapter, search the whole book, and list your marks. It can also add its own highlights, notes, bookmarks and captures, and take you to a place when you ask. It can only change or delete what it made.

## Getting started

1. In the dashboard sidebar, under the Studio group, click **EPUB Reader**. On the left you'll see the "EPUB projects" list. On the right is your Media Library.
2. In the Media Library, go to the folder where the project should live (the top level is fine). Click **New EPUB project**, type a name, and confirm. Studio creates a folder with that name.
3. The new project says "This project has no EPUB yet." Click **Upload an EPUB** and pick the `.epub` file from your computer.
4. Click **Open**, and the reader fills the screen.

Got lots of projects? Type in the **Search projects** box to filter the list.

### Deleting a project

Each project row has a **Delete** button. It asks "Delete project?" and warns: "This deletes the folder with its files, captures, subtitles and annotations." Confirm, and the whole project folder is removed from your Media Library — the book, your captures, and all your marks — and the storage is freed. There's no undo.

If that project's reader is open or minimized, close it first. It can't be deleted until then.

### Which books work

- **Reflowable EPUBs** — the ordinary kind, where the text re-wraps when you change the text size. Most ebooks are like this.
- **Fixed-layout EPUBs are not supported.** These are books where every page is a fixed picture-like layout, such as some comics and children's books. The reader shows "Fixed-layout EPUBs are not supported."
- A file that isn't really an EPUB shows "This file is not an EPUB."

## The reader

**Marks.** Select text to highlight it, underline it, strike it out, put a squiggly line under it, or attach a note to it. Each mark can carry a comment. Your AI sees these comments, so they're a good way to tell it what to make cards from.

**Bookmarks** mark a place in the book so you can come back to it.

**Captures** save one of the book's own pictures — a diagram, a chart, a photo — into the project's captures, as an image file in your Media Library. A capture is a picture that's in the book, not a screenshot: you can't capture a paragraph or a table.

**Your place is remembered.** The reader keeps your reading position for each book, and it follows you to your other devices.

**Reading settings.** You can change the text size and line spacing, and pick a page theme: Default, Light, Sepia, or Dark. The reader also has its own table of contents and search. It works with the dashboard's light and dark themes.

Like the other readers, the EPUB Reader can be minimized to a chip at the bottom left while you use other parts of the dashboard, and you can have several readers open at once. See [Minimize and switch between readers](/docs/anki-studio/pdf-reader/#minimize-and-switch-between-readers).

## Working with your AI

To let your AI see the reader, add the **Studio MCP URL** to Claude or ChatGPT. Find it on the Studio page under "Build with your AI" by clicking **Copy Studio MCP URL**. See [Anki Studio](/docs/anki-studio/) for how it fits with your Anki connection.

**The reader has to be open in a dashboard tab in your browser.** Your AI works on the book you have open there, and nothing else. It can't open a book on its own. If you have the dashboard open in two tabs, only one is connected to your AI at a time: the tab you opened last.

### How your AI finds its way around a book

An EPUB has no page numbers. The text re-wraps to fit your screen and your text size, so "page 40" means nothing. Your AI works with **sections** instead: the parts the book is made of, in reading order, usually one per chapter. It reads the table of contents to learn which section holds which chapter, reads a section's text, and searches for exact passages.

So ask for places the way the book names them — "chapter 3", "the part about mitosis", "what I've selected" — not by page.

### What your AI can and can't change

- **It can only change or delete what it made.** Everything your AI adds is marked as its own. If it tries to change or delete one of your marks, bookmarks or captures, the tool refuses and tells it to ask you.
- **Your words on its items are protected too.** If you type your own text onto something your AI made — a comment on its highlight or capture, a note on its bookmark — it can no longer change or delete that item. Clear the text, and it can again.
- **You can undo what it adds, changes and deletes** in the reader, the same as your own changes.
- **A capture it deletes isn't removed right away.** The image file stays until you close the reader, and is removed then unless you undid the deletion.
- **It moves your view only when you ask.** "Take me to chapter 5" moves the reader. Reading and searching don't move anything, and its search doesn't disturb a search you're running yourself.
- **Your book file is never changed.** Marks are saved to your account, not into the EPUB.

### Reading tools

- **`epub_reader_status`** answers "what am I reading?" It reports the project, the file name, where you are in the book, and the book's details: title, authors, language, publisher.
- **`epub_reader_get_toc`** reads the table of contents.
- **`epub_reader_get_text`** reads the text of one section, or just the text on your screen. A long chapter comes in parts.
- **`epub_reader_search`** finds a word or phrase in the whole book or in one section. It ignores upper and lower case and accents unless told otherwise. On a very large book a search may stop partway and carry on when your AI asks again.
- **`epub_reader_get_selection`** reads the text you have selected right now. Select a passage, then say "explain this" or "make a card from this".
- **`epub_reader_list_annotations`** lists the marks, bookmarks and captures, and says which ones your AI made.
- **`epub_reader_list_images`** and **`epub_reader_get_image`** list the book's pictures and look at one.
- **`epub_reader_get_capture`** fetches one saved capture.

### Tools that move your view

- **`epub_reader_go_to`** moves the reader to a chapter, a search hit, an annotation, or a point partway through the book. It changes nothing in your marks. Your AI is told to use it only when you ask to be shown something.

### Writing tools

- **`epub_reader_add_markup`** highlights, underlines, strikes out, squiggles, or note-marks a passage, with an optional comment. It can mark a search hit or your selection exactly.
- **`epub_reader_add_bookmark`** bookmarks a place, with an optional note.
- **`epub_reader_create_capture`** saves one of the book's pictures into the project's captures. The image is stored in your Media Library and counts against your storage.
- **`epub_reader_set_text`** changes the note on something your AI made.
- **`epub_reader_delete_annotation`** deletes something your AI made.

The full list with every parameter is in the [Studio tool reference](/docs/reference/studio/tools/#epub-reader).

### Things to ask

> What am I reading right now?

> Summarise chapter 4 and make 10 cards from it.

> Explain what I've selected.

> Find every place the book mentions "opportunity cost" and highlight them.

> Take me to where chapter 7 starts.

> Turn my highlights in chapter 2 into cards.

> Capture the diagram in this chapter and make a card from it.

> Remove the highlights you added in chapter 3.

## Limits and plans

| | Free | Paid plan (Plus or Pro) |
|---|---|---|
| EPUB projects | 1 | No plan limit |

Everyone has a hard cap of **100 projects**. If you downgrade, you keep the projects you already have.

- **One EPUB:** up to 100 MB. Books are stored in your Media Library and count against your storage, as do captures. See [Media Library](/docs/anki-studio/media-library/) for the storage numbers.
- **AI answers:** each answer to your AI is capped at about 700 KB. Long chapters are read in parts, and large pictures are sent smaller to fit.
- **Browser:** the reader is tested in Chrome and other Chromium browsers. Safari and mobile browsers haven't been tested.

**Not supported today:** fixed-layout books, screenshots of a page or an area (captures are the book's own pictures), and reply threads on marks (the [PDF Reader](/docs/anki-studio/pdf-reader/) has those).

## Common questions

**Why can't my AI go to page 40?**
An EPUB has no fixed pages. Ask for a chapter, a phrase, or your selection instead.

**Can my AI open a book for me?**
No. You open the project in the reader, and the AI works on what's open.

**Can my AI change or delete my highlights and notes?**
No. It can only change or delete what it made.

**What if nothing is open?**
Your AI gets: *"No PDF, EPUB or video is open in the studio Reader. Open a PDF, EPUB or video project in the Reader page first."* Open the project and ask again.

**My AI says the book is not loaded yet.**
The project is open, but the book is still opening. Wait for the text to appear, then ask again.

**My AI says the book could not be opened.**
The reader is showing an error: the book is fixed-layout, or the file isn't an EPUB. Asking again won't help. Try a different edition of the book.

**My AI used the wrong reader's tools.**
If a PDF or video is the reader on screen, the EPUB tools tell your AI to use the other tools, and the other way round. It should switch on its own; if not, tell it which one you mean.

**My AI says the Reader page is out of date.**
The dashboard tab was open since before Studio was updated. Reload the tab and ask again.

## Next steps

- [Media Library](/docs/anki-studio/media-library/) — where your books and captures are stored.
- [Sandbox](/docs/anki-studio/sandbox/) — draft cards from your book with your AI and see them render before they reach your deck.
- [PDF Reader](/docs/anki-studio/pdf-reader/) — the same idea for PDFs.
- [Video Player](/docs/anki-studio/video-player/) — the same idea for lecture videos on your computer.

---

*Disclaimer: "Anki" is a registered trademark of Ankitects Pty Ltd. AnkiMCP is an independent, community-built project and is **not** affiliated with, endorsed by, or sponsored by Ankitects. MCP is an open standard originated by Anthropic; AnkiMCP is likewise not affiliated with or endorsed by Anthropic.*
