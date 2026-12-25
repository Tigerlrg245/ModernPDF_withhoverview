# ModernPDF

**This project is a fork of [Kevin Bryan's ModernPDF](https://github.com/kevincure/ModernPDF).** All credit for the core PDF viewer and annotation functionality goes to Kevin Bryan. You can find more of his projects at http://www.kevinbryanecon.com/tools.html.

This fork adds:
- **Link hover preview**: Follow internal PDF references up to three previews deep without leaving your current page.
- **Definition reminders**: Hover a dotted-underlined term to recall its earlier definition. No model or network request.
- **Presentation mode**: Click the presentation button to enter fullscreen presentation mode

---

ModernPDF is an ultralightweight PDF reader that supports just enough annotation tools for quick markups. Load a document, drop text or comment pins, sign documents, and read.

**Chrome Extension:** ModernPDF is designed as a Chrome extension. While it may work in other Chromium-based browsers (Edge, Brave, Opera), it is not compatible with Firefox or Safari, which use different extension architectures.

## Install as a Chrome or Edge extension
1. Clone or download this repository to your machine and note the folder location (any folder is fine - just make sure nothing else but these files are in the folder).
2. In **Google Chrome**, open `chrome://extensions`, toggle **Developer mode** on, then click **Load unpacked** and choose the folder. In **Microsoft Edge**, open `edge://extensions`, enable **Developer mode**, and select **Load unpacked** to pick the same folder.
3. (Recommended) After loading, enable **Allow access to file URLs** in the extension card if you plan to open local PDFs from disk.
4. The ModernPDF action button toggles interception on/off. Leave it **ON** for automatic PDF replacement in the custom viewer.

## Workflow
- PDFs will automatically open from the web. If you want to use this for local PDFs, just select Chrome/Edge as the target for PDFs to open. The **Download** button saves a copy to your computer.
- Use the person icon to set your **name and signature**; both values persist between sessions.
- Press 'a' to add a text **annotation**. You can click on it later to edit.
- Press 's' to add your **signature**. You can shrink or expand it.
- Press 'm" to add a **comment**.  You can reply.  The user name chosen in identity is who the comment will appear linked to.
- Press 't' to **select text**. With any text highlighted with your cursor, you can press 'h' to add a permanent yellow **highlight** or 'x' for **strikethrough**.

## Navigation & Layout
- **Arrow keys**: Left/Right change pages, Up/Down scroll the current page.
- '+' and '-' zoom in and out. 'w' makes the page **full width**. '1' reverts to 100% zoom, 'r' toggles **reader mode** in full screen.
- You can click on the page number to jump to a page.
- Ctrl-f jumps to the 'find' bar. Press enter to search.

## Fork Features

### Link Hover Preview
Hover over an internal link to preview its destination without moving the current page. The preview renders the original PDF at up to 840 CSS pixels wide and strips the page margins when it can identify a numbered statement. For a proposition, theorem, or example with a recognizable ending, it crops to the statement instead of displaying a fixed slice of the page. Numbered display equations and figures with captions below them can get dedicated crops too. Ambiguous layouts show a labeled **Context preview**.

Move into the preview and hover a marked internal reference to open another preview. The first preview counts as level one; the stack stops at three. In long previews you can scroll without moving the document. Move out of the stack to dismiss it, or use **Esc** or **Back one preview** to unwind it. With a link focused, **Right Arrow** moves into the first link in its preview once it appears. Clicking a reference still jumps to its destination. Only actual internal PDF links are interactive; plain-text references are not inferred.

Zoom retains the point at the center of the reading pane rather than restoring a percentage of total document height. Page layout updates in place, only nearby pages are repainted, and importing existing PDF comments no longer blocks the first page.

### Definition Reminders
Hover a dotted-underlined term while reading. The viewer scans the PDF in the background and marks later uses of terms it finds in definition headings or phrases like “we define … as” and “is called …”. The viewer matches notation such as `d(t)` and `E_{x,y}` as symbols, using glyph positions to identify subscripts. It prefers an explicit definition (such as `d(t) := …`); otherwise, for recognized notation, it shows the first earlier occurrence as **First use found**. A bare equality or a local “let … be …” statement does not count as a definition. The reminder renders the original PDF region, preserving equation layout and accents; the footer opens the source page. Where the PDF exposes overbars as separate glyphs, barred and unbarred expressions have separate reminders. Hover anywhere on the marked expression, not just the dotted line. In **Help (?)**, enable **Show definition underlines only while holding Alt** to hide the marks while reading; the hover reminders still work. Nothing is sent to a model or server. Detection depends on the wording and PDF text extraction, so not every definition or mention will be marked.

### Presentation Mode
Click the presentation button (bottom left) to enter fullscreen presentation mode. Pages are scaled to fit the screen. Press Escape or click the button again to exit.

This is all deliberately minimal. Rendering is based on pdfjs.
- Signatures are draggable and resizable once placed; use the corner handle or reopen the identity dialog to redraw them at any time.

