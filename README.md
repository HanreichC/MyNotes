<div align="center">

# MyNotes

### Never hit save again.

Type. Close it. It's still there.<br>
The tabs of Notepad++ and the structure of a wiki, with a Markdown editor like Notion. In the look of Liquid Glass, on CachyOS and Windows 11.

<br>

[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](LICENSE)
![Platform: Linux | Windows](https://img.shields.io/badge/platform-Linux%20%7C%20Windows-lightgrey.svg)
![Electron 45](https://img.shields.io/badge/Electron-45-47848f.svg)
![Node 22+](https://img.shields.io/badge/Node-22%2B-5fa04e.svg)

<br>

![MyNotes with a note in the live editor](docs/images/hero.png)

</div>

> [!NOTE]
> MyNotes is a personal project in active development. It runs on Windows 11 and CachyOS, and the automated tests run on Windows 11 and in an Arch Linux container. The interface is in English or German.

> [!WARNING]
> **This project is vibe-coded.** The code was written with an AI coding assistant. Expect rough edges, and read the code before you rely on it. Set up a second backup location before you trust it with anything you can't lose.

<br>

Contents: [Saving](#close-it-kill-it-its-still-there) · [Tabs](#open-a-tab-start-typing) · [Tree](#a-wiki-not-a-pile-of-tabs) · [Markdown](#markdown-without-the-markup) · [JSON](#json-pretty-numbers-intact) · [Code](#still-notepad-at-heart) · [Scribble](#scribble-with-a-pen) · [Look](#glass-light-or-dark) · [Failures](#when-things-go-wrong) · [Tech specs](#tech-specs) · [Install](#download-install-done) · [Building](#or-build-it-yourself-in-two-commands) · [Testing](#tested-again-and-again) · [Limitations](#what-doesnt-work-yet) · [Origins](#origins-and-license)

<br>

## Close it. Kill it. It's still there.

MyNotes has no save button and no "Do you want to save?" dialog. Close the window, restart the computer or kill the process, and every tab comes back with its text, its order and its cursor.

Each open document has its own journal on the local disk. Within 150 ms of a keystroke (1 s once a text is over 1 MB) the change is written there and flushed with `fsync`, and only then does the status bar say **Secured**. Notepad++ backs up every 7 seconds by default. After 1.5 s without typing, or after 10 s at the latest, the note goes to your notes folder. It is written to a temporary file first and then renamed over the old one, so a crash can't leave half a note behind.

Three more things catch what the journal can't:

- The history keeps the state before your first change, a version every 5 minutes and one when you close the tab. Nothing in it is deleted automatically. Right-click a note or its tab and choose `Show History …` to read old versions and bring one back. Your current text goes into the history first, so that step can be undone too.
- Deleting moves a note to `.trash` in your notes folder. `Trash` in the sidebar lists what's there and restores it to where it was. Only emptying the trash deletes for real, along with the versions of those notes, and you have to confirm that.
- A second backup location in the settings, such as another drive or a NAS, gets a copy of your notes and history and follows what you do in the app: rename, move, delete, restore or empty the trash, and the same happens there, even if it was unplugged at the time. It never deletes a file only because that file is missing from the notes folder, so a dead drive can't wipe your backup. A note you delete outside the app while it isn't open therefore stays in the backup.

Your notes are plain files. You can open them with anything, or sync them with Nextcloud, OneDrive or Git.

<br>

## Open a tab. Start typing.

Press `Ctrl+T` and type, the same as in Notepad++. With the first character the tab becomes a real file in the folder `Inbox` (`Eingang` in German), named after the start of its first line (40 characters at most, cut at a word). Right-click the `+` for a new JSON file, or to open a file, a note or a closed tab instead. Rename it or drag it into a folder and the name stays yours from then on. A tab you never typed in leaves nothing behind, and a new note you erased again goes to the trash when you close it.

Closing a tab never asks anything and keeps the note, and `Ctrl+Shift+T` brings it back. A middle click closes a tab too, and its right-click menu closes all the others. Drag tabs to reorder them. To get rid of a note, right-click its tab or its entry in the tree and choose `Move to Trash`.

The status bar shows whether your text is saved, the words and lines of a note, or the line, column and line count in the code editor. In the live editor, a paragraph or list item counts as one line, so the source view of the same note can show more.

To see two notes at once, drag a tab onto the editor and drop it on the left or right half, or choose `Show on the Right` in the tab's menu. Both stay editable, and the arrangement comes back after a restart. The `×` above a side hides it and leaves its tab open.

<div align="center">

![Two JSON files side by side with their differences marked](docs/images/compare.png)

</div>

To compare them as in WinMerge, press **Compare** in the pill above the two (`Ctrl+Alt+D`). Equal lines line up, both sides scroll together, changed lines and words are marked, and `Alt+↓` and `Alt+↑` jump between the differences. You can keep typing on both sides. Markdown shows its source while you compare and goes back to the live view afterwards. It stays off until you turn it on.

<br>

## A wiki. Not a pile of tabs.

The sidebar shows your notes folder as a tree, with folders and subfolders as deep as you like. Drag notes and folders to move or sort them, like the page tree in Confluence. Your order is kept in `.mynotes/order.json`, so it travels with the folder.

Moving and renaming never overwrite anything: a taken name gets a number. Open tabs and the history follow the file. The filter narrows the tree as you type, `Ctrl+P` opens a note by name and `Ctrl+Shift+F` searches all notes, with regular expressions if you want them. The button next to the name hides the sidebar when you want the whole window for writing, and dragging its edge makes it wider.

Right-click the tree to create a note or folder in that spot, and an entry to rename it, move it, show it in your file manager or see its history. With the keyboard, the arrow keys walk the tree, `F2` renames and `Del` moves to the trash.

<div align="center">

![The menu with what a note can be converted to](docs/images/convert.png)

</div>

Right-click a note or its tab and choose `Convert …` to turn it into something else. The menu only offers what works for that file: JSON to CSV and CSV to JSON, text to JSON, Markdown to HTML, Base64 and hex in both directions, URL encoding in both directions. The result is a new note right below the original, which stays as it is, and it opens straight away. As with formatting, big numbers and `1.0` stay intact. CSV turns into JSON with numbers and `true`/`false` as such, and `00123` stays a string so it keeps its zeros. Text without a table or `key: value` lines becomes a list with one entry per line. Files up to 32 MB can be converted. Converting fixes the order of that folder, so notes you create there later go to the end instead of sorting by name.

You choose the notes folder in the settings. Switching copies everything to the new folder and checks every file against a checksum, and the old folder stays as it is.

<br>

## Markdown without the markup.

<div align="center">

![The slash menu in the live editor](docs/images/slash.png)

</div>

Type `# ` and you have a heading. `**bold**` turns bold, `~~this~~` strikes through, `` `this` `` becomes code and `- [ ] ` becomes a checkbox. You see the formatted text, and the file on disk is ordinary Markdown.

`/` opens the block menu with headings, lists, checklists, quotes, code blocks with highlighting, JSON blocks, tables and dividers. Select text and a formatting bar appears for bold, italic, strikethrough, code and links, and `Ctrl` + click opens a link. Inside a table, the same bar adds and removes rows and columns or the whole table. A pasted image lands in the notes folder.

`Tab` nests a list item, goes to the next table cell and indents in a code block. In running text it indents with two em spaces, because a real tab at the start of a line would turn it into a code block the next time the note is read.

`Ctrl+/` shows the Markdown source of any note and switches back.

> [!IMPORTANT]
> The live editor writes the Markdown again when it saves, so your file may change in ways you didn't type. `5 * 3` can become `5 \* 3` and a `*` list can become a `-` list, with the same meaning. Opening a note never writes to it, and the untouched original goes into the history before the first change. A note whose meaning would change, with embedded HTML for example, opens in the source view instead, and a message offers to edit it live anyway.

<br>

## JSON. Pretty. Numbers intact.

<div align="center">

![Pretty-printed JSON in the code editor](docs/images/json.png)

</div>

Paste JSON and it's formatted. In an empty note it turns the note into a `.json` file, in a note with text it becomes a code block, and in a `.json` file the whole file is formatted if the result is valid JSON. There, `Ctrl+Z` takes only the formatting back and keeps what you pasted. `Ctrl+Shift+V` pastes into a code block exactly as it is.

Opening a file never formats it, so a layout someone arranged by hand stays. To format by hand, press `Ctrl+Alt+J` or `Format` in the status bar of a `.json` file. The keys also work on the selection or the code block under the cursor, and `Ctrl+Alt+Shift+J` compresses it again.

Most formatters parse the JSON and print it back, which rounds `12345678901234567890`, turns `1.0` into `1` and drops duplicate keys. This one only touches whitespace. If the JSON is broken it changes nothing and tells you the line and column.

<br>

## Still Notepad++ at heart.

Everything that isn't Markdown opens in the code editor, built on CodeMirror, which leaves your text exactly as it is. Syntax highlighting covers 143 languages, with line numbers and folding. Encoding and line endings are kept, and you can change them in the status bar (UTF-8, UTF-16, Windows-1252, LF, CRLF, CR). Spelling is switched on per note in the status bar too, German and English at once. Switching it on checks the whole note, not only what you type next, and a right click on an underlined word offers corrections. The dictionaries come with the app, so nothing goes online. Open any file with `Ctrl+O`, by drag and drop or from the command line.

The main shortcuts are below. `F1` or `Keyboard Shortcuts` in the sidebar shows all of them in the app.

| Keys | Does |
|------|------|
| `Ctrl+T`, `Ctrl+W`, `Ctrl+Shift+T` | New tab, close tab, bring it back |
| `Ctrl+Tab` | Next tab |
| `F1` | All shortcuts |
| `Ctrl+Alt+J`, `Ctrl+Alt+Shift+J` | Format JSON, compress it |
| `Ctrl+Alt+D` | Compare the two tabs side by side, or stop |
| `Alt+↓` / `↑` | Next or previous difference while comparing |
| `Ctrl+P` | Open a note by name |
| `Ctrl+Shift+P` | All commands: sort lines both ways, remove duplicates and empty lines, trim, upper and lower case, word wrap |
| `Ctrl+F`, `Ctrl+H` | Find and replace, with regular expressions, in both editors |
| `Ctrl+Shift+F` | Search all notes |
| `Ctrl+S` | Write to the notes folder right now, if you can't help it |
| `Tab`, `Shift+Tab` | Indent and take it back, a selection line by line |
| `Esc`, then `Tab` | Leave the editor with the keyboard |
| `Ctrl+D`, `Ctrl+L` | Duplicate line, delete line |
| `Ctrl+G` | Go to line |
| `Ctrl+Shift+↑` / `↓` | Move line |
| `Alt+Shift+↑` / `↓` | One more cursor above or below, in both editors: type, paste or delete on all lines at once, `Esc` ends it |
| `Alt` + drag, `Ctrl` + click | Column selection, another cursor (code editor) |
| `Ctrl+,` | Settings |

<br>

## Scribble. With a pen.

Right-click the `+` and choose `New Scribble` for a sheet with a fine dot grid. A pen tablet is best, the mouse works too. It's the scribble of [MyCAD](https://github.com/HanreichC/MyCAD), with the same pens, shapes and handwriting.

- **Pens:** Pencil, Fineliner and Marker in five colors. Press harder for a thicker line. Erase with the back of the pen, or press `E` (`E` again goes back to the pen).
- **Clean shapes:** hold the pen still for a moment at the end of a stroke and it becomes a line, arc, circle, ellipse, triangle or rectangle. Lines snap level, plumb and to stroke ends.
- **Shapes and Fill:** drag out a line, arrow, rectangle, triangle, hexagon, circle or ellipse. `Fill` colors a closed shape or an area you draw around.
- **Select** (`V`): tap strokes or draw around them, then drag. A small bar recolors or deletes them. `Text` writes on the sheet with the keyboard.
- **Tidy handwriting:** a second after you lift the pen, your words line up: straight, the same size and slant, still in your own hand. Small drawings stay as drawn. `Ctrl+Z` brings back the raw version. Every step can be switched off in the settings under `Pen & Handwriting`.
- **Reads handwriting** offline, with a German model: the search across notes finds what you wrote, and the scribble is named after its first line. Sizes get CAD notation: `o12` → `Ø12`, `2x45` → `2×45°`, `25mm` → `25 mm`.
- **Only the Sheet** (`Tab`) folds the sidebar and the status bar away. `L` fits everything into view, the wheel scrolls, `Ctrl` + wheel zooms.

A scribble is an SVG file in your notes folder, so any browser shows it and a Markdown note can show it as an image. Your handwriting, as read, is in it as text.

**Graphics tablet:** `Settings` › `Graphics Tablet` sets what each key on the tablet and on the pen does, with a suggestion for the Huion H640P. Press a key and its row lights up; a tablet that isn't in the list learns its keys that way. On Linux MyNotes reads the keys itself. It needs a udev rule once for that, which `Allow Access` or `install.sh` sets up (the same rule as MyCAD's). If KDE still puts the keys on shortcuts, MyNotes ignores those. On Windows the Huion driver sends the keys: give them `Ctrl+Alt+Shift+F1` to `F6` for MyNotes.

<br>

## Glass. Light or dark.

<div align="center">

![MyNotes in dark mode](docs/images/dark.png)

</div>

The look follows [MyStyle](https://github.com/HanreichC/MyStyle), like MyPods and MyCAD: `tokens.css` and `components.css` are copied over unchanged. The sidebar and tabs are glass panes over the content. The appearance is light, dark or follows the system, and a Liquid Glass slider goes from clear to tinted. Increase contrast, Reduce transparency and Reduce motion are built in.

If transparency effects are off in Windows, MyNotes follows and shows a matte surface instead.

The settings (`Ctrl+,`) also hold the language (English, German, or the system's), the text size, word wrap, the JSON indent (2 spaces, 4 spaces or a tab) and full width, which starts notes at the left instead of the middle. A double click on the title row maximizes the window.

<br>

## When things go wrong.

| What happens | What MyNotes does |
|--------------|-------------------|
| The app crashes or gets killed | At the next start every journal is read back and your text returns. A half-written last record is detected and dropped. |
| The window crashes | It reloads with all its tabs. |
| The notes folder is gone (USB stick, network, full disk) | You keep typing into the journal, the status bar warns you and MyNotes retries every 5 s. It never creates a replacement folder where the stick used to be. |
| A file is locked by a virus scanner or OneDrive | MyNotes retries with growing pauses, then treats it like a missing folder. |
| A file changed outside the app, your tab is unchanged | The tab reloads. The previous state stays in the history. |
| A file changed outside the app, your tab has edits | Your tab keeps its text and the other version lands next to it as `Name (changed outside 2026-11-04 1532).md`. |
| A note was deleted outside the app | If it was open, its last state goes to the trash. |
| The backup location is gone | The status bar says so and your notes carry on. Renames and deletes wait and are caught up later, even after a restart. |
| You type a character the file's encoding can't hold | The file switches to UTF-8, keeps the character and tells you. |
| You start MyNotes twice | The running window comes to the front and opens the file. |

<br>

## Tech specs

| | |
|---|---|
| Platform | CachyOS and Windows 11 |
| Interface | MyStyle with glass, light, dark or automatic, English or German |
| Live editor | TipTap (ProseMirror), Markdown on disk |
| Code editor | CodeMirror 6, 143 languages |
| Saving | Journal with `fsync` within 150 ms, atomic write to the folder after 1.5 s |
| Safety net | History, trash, conflict copies, second backup location |
| Storage | Plain files in a folder you choose |
| Encodings | UTF-8, UTF-16 LE and BE, Windows-1252, with LF, CRLF or CR |
| File size | Up to 128 MB; Markdown above 2 MB opens as source |
| Spelling | German and English, per note, Hunspell dictionaries included (on Windows the system checks German) |
| Scribble | Pen pressure, shapes, tidy handwriting; reading handwriting with DE·HTR v2 (onnxruntime-web, offline) |
| Graphics tablet | Keys on the tablet and the pen; tablet keys read from `/dev/input` on Linux, from the Huion driver on Windows |
| Runtime | Electron 45, sandboxed window, no network requests of its own |
| License | GPL-3.0 |

<br>

## Download. Install. Done.

The latest version is always on the [Releases](https://github.com/HanreichC/MyNotes/releases/latest) page. Every push to `main` becomes a release `vX.Y.N` once the tests pass on both systems.

On Windows, run `MyNotes-x64.msi`. It installs for your user, without administrator rights. It isn't signed, so SmartScreen warns you the first time.

On CachyOS, run the AppImage, with nothing to install:

```sh
chmod +x MyNotes-x86_64.AppImage
./MyNotes-x86_64.AppImage
```

Or build this checkout as an Arch package and install it. All you need is Podman, and running it again updates:

```sh
./install.sh
```

### Where your data lives

| What | Windows | CachyOS |
|------|---------|---------|
| Notes (changeable in the settings) | `%USERPROFILE%\MyNotes` | `~/MyNotes` |
| Journal, history, settings | `%LOCALAPPDATA%\MyNotes` | `~/.local/share/MyNotes` |

The journal stays on the local disk on purpose, so it keeps working when the notes folder is on a network drive or gets unplugged.

<br>

## Or build it yourself. In two commands.

```sh
npm ci
npm start
```

You need Node.js 22 or newer. Everything else stays in the project folder. `npm run dist` builds the packages into `release/`.

For Linux there is an Arch dev container in [`.devcontainer/`](.devcontainer), so the packages and tests match CachyOS.

<br>

## Tested. Again and again.

```sh
npm test      # storage core, kill loop, JSON formatter, conversions, encodings, translations
npm run e2e   # the real app in a real window
```

`npm test` writes to the store from a separate process and kills it at a random moment, 25 times in a row. Every acknowledged line has to be there afterwards. The other tests go through each recovery case, paths that try to leave the notes folder, and every encoding byte for byte.

`npm run e2e` drives the real app: it types, kills the process, starts again and checks that the text is back in the tab and in the file. It also crashes the window, drags notes into folders, restores old versions and opens Markdown samples to check that opening changes nothing. Both run on Windows 11 and in the Arch container.

<br>

## What doesn't work (yet).

- Absolute safety doesn't exist. In a power cut, the last 150 ms of typing can be missing. If the disk dies and no second backup location is set up, your notes die with it. MyNotes also can't detect an SSD that confirms a flush it hasn't done. The kill test proves crash safety. Proving power-loss safety would take pulling the plug on real hardware.
- Resizing the window with a real mouse is untested too: Windows reports the edges correctly, but nobody has dragged one yet.
- Text typed in the first few milliseconds after `Ctrl+T`, before the new tab exists, lands in the previous tab.
- The glass has blur, tint and rim, but not the refracting lens of MyPods and MyCAD, which comes from their Qt shader.
- Macros, hex view, plugins and links between notes aren't implemented. They come if they turn out to be missed. Comparing shows differences but can't copy a change to the other side with one click yet.
- Sync between computers isn't built in. Use Nextcloud, OneDrive or Git on the notes folder; conflicts end up as copies next to the note.
- The history of a note only grows until the note is deleted for good. Notes are small, but nothing thins it out yet.
- Pasted images stay in `.mynotes/assets` after the note that used them is deleted.
- Search skips files above 5 MB and stops at 500 hits.
- The graphics tablet support was built without a tablet at hand, against an emulated one and what MyCAD measured on a Huion H640P. Which pen button is the lower one, and the pressure curve on Windows, are still to be checked on the real device.
- Reading handwriting runs in WebAssembly, slower than in MyCAD: tidying comes about two seconds after the pen lifts instead of one, and a full page takes a moment to search.
- A scribble can't be drawn on inside a Markdown note yet. Embedded as an image (`![](Scribble.svg)`) it shows, but drawing happens in its own tab.
- On Windows, Windows itself checks German and gives Electron no suggestions. A misspelled German word is underlined, but the right click only offers English corrections, or none.

<br>

## For developers.

Everything about keeping text safe is in [`src/main/store.js`](src/main/store.js), which has no Electron in it, so the tests can kill it for real. The window is plain JavaScript without a framework, in [`src/renderer/`](src/renderer). The plan and the reasoning are in [`docs/PLAN.md`](docs/PLAN.md) (German).

<br>

## Origins and license.

MyNotes takes its idea from [Notepad++](https://github.com/notepad-plus-plus/notepad-plus-plus) and no code from it. It is built on [Electron](https://www.electronjs.org), [TipTap](https://tiptap.dev), [CodeMirror](https://codemirror.net), [marked](https://marked.js.org) and [ONNX Runtime Web](https://onnxruntime.ai), all under the MIT license, reads handwriting with [DE·HTR v2](https://huggingface.co/naeyn/de-htr-web-v2) under the Apache-2.0 license (training data and their attribution in [`docs/htr`](docs/htr)), and ships the [Inter](https://rsms.me/inter/) typeface under the SIL Open Font License. Thanks to everyone who works on them.

MyNotes is licensed under the [GNU General Public License v3.0](LICENSE). The libraries and the typeface keep their own licenses.

<sub>MyNotes is an independent project and is not affiliated with Notepad++, Notion Labs, Inc., Atlassian or Apple Inc. Notion and Confluence are trademarks of their owners, and Liquid Glass is a design language by Apple. The names are used here only to describe style and behavior.</sub>
