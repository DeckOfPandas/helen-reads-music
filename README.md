# Helen Reads Music

Sheet music in, MusicXML out, ready for Sibelius. Audiveris does the
reading. The tools here check its work against the page and correct it,
which turns out to be most of the job.

## What it does

Audiveris is good, and wrong often enough to matter. It drops rests,
misreads rhythms, ignores hi-hats, and splits every instrument into a new
part per page. So:

- Every piece is read twice, at 300 DPI and sharper. Each read fills the
  other's gaps.
- A PDF exported from notation software is a drawing, with every notehead
  at an exact place. Each bar is read from that as well, and the drawing
  wins.
- Lyrics, chord symbols and singers' names are read from the PDF's text,
  where it kept any, rather than guessed from the shapes.
- Guitar tab is read from the drawing. Audiveris doesn't read tab at all.
- Parts that double each other check each other. Scans need this most:
  there's no drawing to consult.
- The split parts go back together as instruments, with the
  transpositions, keys and time signatures Audiveris missed.
- Two parts can share a stave, to fit a Sibelius template with fewer
  staves than the score.

Drums on a scan too poor for Audiveris are transcribed by eye. Not mine.

## Reading a piece

1. Put the PDFs, or photos of the pages, in `library/<piece>/`.
2. Ask Claude to read it. The `read-sheet-music` skill has the steps, and
   Claude asks me anything only I can decide, such as which parts share a
   stave.
3. Open `library/<piece>/omr/<piece>-merged.musicxml` in Sibelius.

Without Claude, `python3 tools/omr/process.py library/<piece>`. A 23-page
score takes about 20 minutes, then lists every bar it can't vouch for.
Someone has to look at those.

## What it can't do yet

- Tuplets and grace notes from the drawing. Reported, not fixed.
- Lyrics a PDF draws as shapes. Those are whatever Audiveris read.
- Fingered tremolos from a scan.
- A grace note Finale printed full size. The bar doesn't add up, and a
  person has to say why.

Scans read worse than drawings, as you'd expect from a photocopy.

## The music isn't here

The scores are licensed to me, and a push publishes them. So every score,
and everything made from one, lives in the gitignored `library/`, and a
hook stops it reaching git. The tests make their own music at run time.

## Where things are

| | |
|---|---|
| `tools/omr/` | The tools. Its README explains each one |
| `.claude/skills/read-sheet-music/` | The steps, in order, for Claude |
| `tests/` | `python3 -m pytest -q` |
| `.devcontainer/` | The container, from my kit, `helen-contains-claude-webdev` |
| `CLAUDE.md` | The rules Claude works by |

## Running it

Docker and `python3` on the host. `bash .devcontainer/run.sh`, then
`claude`. Audiveris is in the image (`WITH_AUDIVERIS=1` in
`.devcontainer/kit.env`) and runs on x86_64 only.
