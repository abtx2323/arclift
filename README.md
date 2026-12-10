# ArcLift

**Arc Browser emergency exporter & universal Spaces migrator. 100% client-side.**

Rescue your Arc **Spaces, nested folders, Split Views, Favorites (Top Apps), Pinned tabs and Unpinned (Today) tabs** from `StorableSidebar.json`, then import them into Chrome, Brave, Firefox, Safari, Edge, Vivaldi, Zen Browser or Obsidian. Nothing is uploaded: the file is parsed and converted inside your browser tab.

### ▶ Live app: **https://abtx2323.github.io/arclift/**

![License: MIT](https://img.shields.io/badge/license-MIT-a26bff) ![Zero dependencies](https://img.shields.io/badge/dependencies-0-4cc9f0) ![No backend](https://img.shields.io/badge/backend-none-3ddc97) ![Single file](https://img.shields.io/badge/app-one%20HTML%20file-ff6b8b)

---

## Why this exists

- **Arc is going away.** The Browser Company [is sunsetting Arc on December 22, 2026](https://techcrunch.com/2026/10/22/arc-browser-sunsets-december-22-as-the-browser-company-doubles-down-on-dia/). After that date Arc won’t open, so you can’t reach your Spaces from inside it.
- **Your sidebar only exists on your disk.** Arc keeps it in `StorableSidebar.json`, a Swift-encoded file that no other browser can import. Arc’s built-in bookmark export flattens or drops Spaces, Split Views and Today tabs.
- **Your tabs are private.** Years of pinned tabs reveal a lot about you. ArcLift never sends them anywhere. Its Content-Security-Policy (`default-src 'none'; connect-src 'none'`) blocks the page from making any network request.

## Quick start (60 seconds)

1. **Back up the file.** Copy `StorableSidebar.json` to your Desktop (paths below).
2. Open **[the app](https://abtx2323.github.io/arclift/)** and drop the file in (or click **Load Sample Data** to try it first).
3. Untick any Spaces you don’t want, and choose whether to include Favorites and Today tabs.
4. Download **Bookmarks HTML**, **Markdown** or **JSON**, then import it (instructions below).

### Where is `StorableSidebar.json`?

| OS | Path |
|---|---|
| macOS | `~/Library/Application Support/Arc/StorableSidebar.json` |
| Windows | `%LOCALAPPDATA%\Packages\TheBrowserCompany.Arc_ttt1ap7aakyb4\LocalCache\Local\Arc\StorableSidebar.json` |

**macOS:** in any file picker, press <kbd>⌘</kbd><kbd>⇧</kbd><kbd>G</kbd> and paste the path. **Windows:** paste the path into the picker’s *File name* box. The app has one-click copy buttons for both.

## What gets exported

| Arc concept | Bookmarks HTML | Markdown | JSON |
|---|---|---|---|
| Space (with emoji) | Folder `🏠 Personal` | `## 🏠 Personal` | `spaces[]` |
| Pinned tabs & nested folders | Folders, order kept | Nested bullets | `pinned[]` tree |
| Unpinned / Today tabs | `Today (Unpinned)` subfolder | `### 🕒 Today` | `unpinned[]` |
| Split View | Folder `Split View: A \| B` | `⫽` bullet group | `type: "splitView"` |
| Favorites / Top Apps | `Favorites` folder per profile | `## ⭐ Favorites` | `favorites[]` |
| Custom tab names, creation dates | ✓ | ✓ (names) | ✓ |

Notes, Easels and other items without a URL are skipped and counted in the summary. Internal pages (`arc://`, `chrome://`, `about:`) are skipped by default; you can turn that off.

## Import into your new browser

All browsers below use the **Bookmarks HTML** file (`arc-bookmarks-YYYY-MM-DD.html`). Leave **“Wrap everything in one folder”** on and everything lands in a single `Arc Export YYYY-MM-DD` folder, easy to find, move or delete.

### Chrome
1. Open `chrome://bookmarks`.
2. Click **⋮** (top right) → **Import bookmarks**.
3. Select the `.html` file. It appears under **Bookmarks bar → Imported**.

### Brave
1. Open `brave://settings/importData` (Settings → Get started → *Import bookmarks and settings*).
2. Choose **Bookmarks HTML File** from the dropdown → **Choose file**.
3. Select the `.html` file.

### Firefox
1. Press <kbd>Ctrl</kbd><kbd>Shift</kbd><kbd>O</kbd> (Mac: <kbd>⌘</kbd><kbd>⇧</kbd><kbd>O</kbd>) to open the Library.
2. **Import and Backup** → **Import Bookmarks from HTML…**
3. Select the `.html` file. It’s added to the *Bookmarks Menu*.

### Safari
1. **File** → **Import From** → **Bookmarks HTML File…**
2. Select the `.html` file. Safari puts it in an **Imported** folder.

### Zen Browser
Zen is Firefox-based, so it uses the same Library window:
1. Press <kbd>⌘</kbd><kbd>⇧</kbd><kbd>O</kbd> (Windows/Linux: <kbd>Ctrl</kbd><kbd>Shift</kbd><kbd>O</kbd>).
2. **Import and Backup** → **Import Bookmarks from HTML…** → select the file.
3. To rebuild a Space as a Zen Workspace, switch to that Workspace, right-click the matching bookmark folder → **Open All in Tabs**, then pin what you want.

### Edge, Vivaldi & Obsidian
- **Edge:** `edge://favorites` → **⋯** → **Import favorites** → *Favorites or bookmarks HTML file*.
- **Vivaldi:** Vivaldi menu → **File** → **Import from Applications or Files** → *Bookmarks HTML File*.
- **Obsidian / Notion / Logseq:** drop `arc-spaces-YYYY-MM-DD.md` into your vault, or use Notion’s **Import → Text & Markdown**.

## Privacy

- **Zero backend:** it’s a static HTML file on GitHub Pages.
- **Zero uploads:** the file is read with the browser’s File API and never leaves the tab.
- **Zero tracking:** no analytics, cookies, fonts, CDNs or third-party scripts.
- **Enforced, not promised:** the page’s CSP blocks every outgoing request, including `fetch`, XHR, images, fonts and beacons. Open DevTools → Network while you use it: after the page loads, nothing goes out.
- **Works offline:** save the page (or clone the repo) and open `index.html` with Wi-Fi off.
- **Locked-down scripts:** only ArcLift’s own two scripts can run (pinned by SHA-256 in the CSP, no `'unsafe-inline'`), and Trusted Types blocks HTML-injection sinks. A malicious tab title in your file can’t run code.

See [SECURITY.md](SECURITY.md) for the full threat model, how to verify the live page against the source, and how to report a vulnerability privately.

## Local development & self-hosting

There’s no build step, no `node_modules` and no dependencies.

```bash
git clone https://github.com/abtx2323/arclift.git
cd arclift

# Option A: just open it
open index.html            # macOS  (Windows: start index.html, Linux: xdg-open index.html)

# Option B: serve it (optional; the clipboard API is friendlier on http://localhost)
python3 -m http.server 8000   # → http://localhost:8000
```

### Editing the scripts

The CSP allows only the exact bytes of the two inline `<script>` blocks. If you change either one, the page will refuse to run it until you update the hashes in the `Content-Security-Policy` meta tag. Print the new values with:

```bash
python3 -c "import re,hashlib,base64;s=open('index.html',encoding='utf-8').read();[print(\"'sha256-%s'\"%base64.b64encode(hashlib.sha256(b.encode()).digest()).decode()) for b in re.findall(r'<script\\b[^>]*>(.*?)</script>',s,re.S)]"
```

Replace the two `'sha256-…'` values in `script-src` with the output, in the same order. If the page stops working after an edit, check DevTools → Console for a CSP error.

**Host your own copy on GitHub Pages:** fork the repo → **Settings → Pages** → *Deploy from a branch* → `main` / `(root)` → Save. Your copy goes live at `https://<your-username>.github.io/arclift/`.

### How the parser works

`index.html` holds two scripts: a pure, DOM-free **core** (`<script id="arclift-core">`) and the UI.

- Arc writes Swift `Codable` dictionaries as **alternating arrays**, `["id", {…}, "id", {…}]`. The core also accepts plain object maps, `[id, obj]` tuple arrays, self-identifying object arrays, and the legacy `sidebarSyncState` `{ "value": … }` wrappers.
- It merges `spaces` and `items` across every entry in `sidebar.containers`, resolves each Space’s `pinned` / `unpinned` container from `containerIDs` (or the newer object-keyed `newContainerIDs`), and reads Favorites from `topAppsContainerIDs` per profile.
- Children follow **`childrenIds` order**. If `childrenIds` is missing, it falls back to `parentID` back-links.
- A global visited set plus a depth cap makes **circular, duplicate and dangling references** harmless. A 20,000-tab sidebar parses and exports in about 0.1 s.
- All file content is rendered with `textContent` and HTML-escaped in exports, so a hostile tab title can’t inject markup.

### JSON export format (`arclift.v1`)

```jsonc
{
  "format": "arclift.v1",
  "stats": { "spaces": 3, "links": 29, "folders": 10, "splits": 2, "favorites": 6 },
  "favorites": [{ "profile": "Default", "items": [/* nodes */] }],
  "spaces": [{
    "title": "Personal", "emoji": "🏠", "profile": "Default",
    "pinned":   [{ "type": "folder", "title": "Finance", "children": [
                   { "type": "tab", "title": "IRS", "url": "https://www.irs.gov/", "createdAt": "2024-…Z" } ] }],
    "unpinned": [/* nodes */]
  }]
}
```

## Troubleshooting

- **“No Arc Spaces or Favorites were found.”** You probably picked `StorableArchiveItems.json` or another file. Use `StorableSidebar.json` from the path above.
- **Can’t see `~/Library` on macOS?** It’s hidden. Use <kbd>⌘</kbd><kbd>⇧</kbd><kbd>G</kbd> in the file picker and paste the path.
- **Will this still work after Dec 22, 2026?** Yes, as long as you still have the file. ArcLift doesn’t need Arc to be installed or running.

## Contributing

Issues and PRs are welcome, especially anonymized samples of unusual `StorableSidebar.json` structures. Please strip URLs and titles first. Keep it dependency-free and single-file.

## License

[MIT](LICENSE). ArcLift is an independent project and is not affiliated with or endorsed by The Browser Company. “Arc” is a trademark of its owner.
