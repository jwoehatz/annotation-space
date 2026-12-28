# Annotation Space

A single-file browser tool for annotating a corpus of quotes or dialogue lines: themes,
tone, custom axes, notes, and mute — with a context pane that shows each line among its
neighbors from the same source.

**No accounts, no server, no tracking.** Everything runs in your browser; your data never
leaves your machine.

## Use it

Open `index.html` in any browser (served over HTTP or from a local folder — see below), then:

1. **Load annotations** — pick a `.jsonl`, `.json`, or `.csv` file of records.
2. Tag each record: click **+ theme** to add tags, click the tone badge to cycle tones,
   toggle the custom axis buttons, add notes, or mute records you want to exclude.
3. Filter by search, season, theme, tone, axis, or mute state.
4. **Export annotations** — copy the JSONL out and save it. Re-load it next session to
   continue where you left off.

A `sample-data.jsonl` is included so you can try the flow immediately.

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

Missing fields are tolerated; extra fields are preserved on export.

## Serving locally

The Load button works from `file://` in most browsers. If yours blocks it:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Notes

- The two boolean axis buttons are labeled **A mof** / **B open** in this build — they're
  generic toggles; treat them as whatever two axes your project measures.
- CSV import expects a header row; JSONL is the preferred round-trip format.
- Everything is client-side: no network calls except reading the file you load.

## License

MIT for the code in this repository. You own whatever data you load.
