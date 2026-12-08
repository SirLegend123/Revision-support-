# Adding revision materials

Everything in `materials.json` appears in the planner's **Materials** tab. Sophie can open each item, tap **Plan it** to put it in a session, and mark it done. Anything added in the last 7 days gets a **New** badge.

## Add a website or video

On GitHub, open `materials.json`, tap the pencil (Edit), and copy one block. Change the details, and make sure a comma separates the blocks:

```json
{
  "id": "bio-cells-video",
  "subject": "Biology",
  "title": "Cell structure video",
  "type": "Video",
  "url": "https://www.youtube.com/watch?v=...",
  "topic": "Cell division",
  "note": "Watch, then draw and label an animal and a plant cell from memory.",
  "added": "2026-12-10"
}
```

- `id`: any short name with no spaces. Each item needs a different one.
- `subject`: spell it the same way as in Sophie's Subjects tab so it gets her colour.
- `type`: anything you like, for example Video, Website, Worksheet, Quiz or Past paper.
- `added`: today's date as YYYY-MM-DD, which gives the item the New badge.
- `topic` and `note` are optional.

Then tap **Commit changes**. Sophie sees the new item next time she opens the planner.

## Add a PDF or worksheet

1. Open the `materials` folder, then tap **Add file → Upload files**. Use a simple file name with no spaces, such as `maths-quadratics.pdf`.
2. Add a block to `materials.json` with `"url": "materials/maths-quadratics.pdf"`.

## Add notes to read in the planner

Leave out `url` and add `"text"` with the notes. Start a new line with `\n`. See the Macbeth and French examples.

## Easiest option

Ask Claude to "add this to Sophie's revision materials" with the link or file, and it will update the file for you.
