# Annotation Space

A single-file browser tool for annotating a corpus of quotes or dialogue lines: themes,
tone, custom axes, notes, and mute — with a context pane that shows each line among its
neighbors from the same source.

**No accounts, no server, no tracking.** Everything runs in your browser; your data never
leaves your machine unless you explicitly sync it to your own private repo.

## Use it

Open the page, then either **drag a `.zip` onto it** or click **Load annotations** and pick
a `.jsonl`, `.json`, `.csv`, or `.zip`.

A zip is the easiest way to hand someone a corpus: drop the whole bundle and the tool finds
the data file inside it (preferring the `.jsonl` with the most lines) and loads it. No
unzipping, no picking files.

Then:

1. Tag each record: click **+ theme** to add tags, click the tone badge to cycle tones,
   toggle the custom axis buttons, add notes, or mute records you want to exclude.
2. Filter by search, season, theme, tone, axis, or mute state.
3. **Export annotations** — copy the JSONL out and save it. Re-load it next session.

A `sample-data.jsonl` is included so you can try the flow immediately.

## Saving your work

Annotations live in the tab until you save them. There are three ways, easiest first.

### 1. Autosave to a file (recommended — no account, no token)

Click **Autosave to file** once and pick where to save. From then on, every edit is written
straight to that file on your disk, about a second after you stop typing. The browser
remembers the file, so it keeps working next time you open the page.

Put that file in **iCloud Drive, Dropbox, OneDrive, or Google Drive** and it syncs to your
other machines for free — that's your datastore, and it's just a file you own.

Requires Chrome, Edge, or Brave (the File System Access API). Safari and Firefox fall back
to Export.

### 2. Export / import

**Export annotations** → copy the JSONL → save it wherever you like. Load it next session
to continue. Works in every browser, no permissions involved.

### 3. Sync to a private GitHub repo (optional)

If you want version history and a copy on GitHub, click **Sync**. The repo is prefilled with
a default private datastore, so you only need a token:

1. Create a fine-grained token: Settings → Developer settings → Personal access tokens →
   Fine-grained tokens. Scope it to **only** `jwoehatz/annotation-data` with
   **Contents: Read and write**. Nothing else.
2. Paste the token in the Sync dialog. **Save & test**, then **Push now**.

Want your own repo instead? Edit the Repo field — or click **reset to the default** to come
back.

## Data format

One JSON object per line (JSONL). Recognized fields:

| Field | Meaning |
|---|---|
| `id` | unique number |
| `quote` | the text of the line (alias: `text`) |
| `season`, `episode`, `ep_title`, `scene`, `speaker` | grouping + context metadata |
| `tone` | one of: matter-of-fact, humorous, wistful, philosophical, gruff, tender |
| `themes` | array of 1–3 lowercase tags |
| `addressee`, `usable_when`, `type`, `notes` | free text |
| `muted` | boolean — excluded from use |
| `mof`, `open` | custom boolean axes (rename to whatever your project needs) |

Missing fields are tolerated; extra fields are preserved on export. The context pane groups
by `episode`, falling back to `chapter`, then to a single bucket.

## Serving locally

The Load button and drag-drop work from `file://` in most browsers. If yours blocks it:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Notes

- The two boolean axis buttons are labeled **A mof** / **B open** in this build — they're
  generic toggles; treat them as whatever two axes your project measures.
- CSV import expects a header row; JSONL is the preferred round-trip format.
- Zip reading uses the browser's built-in `DecompressionStream` — no library, no CDN.
- Everything is client-side: no network calls except reading the file you load and, if you
  configure it, `api.github.com` for sync.

## License

MIT for the code in this repository. You own whatever data you load.
