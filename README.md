# muse-writer

A portable fiction-writing program for working with an AI muse. It encodes two things:

1. **How the muse behaves** — `constitution.md`: working modes, rules of engagement, teaching protocol.
2. **What good fiction craft is** — `craft/`: distilled best practices from the standard professional canon, written as working references the muse cites during drafting, not essays to read cover-to-cover.

## Wiring it into a project

The program is *referenced*, never copied. Add this block to the project's `CLAUDE.md`:

```markdown
# Writing program
This project uses the muse-writer program. Read
/home/greg/dev/muse-writer/constitution.md at session start and follow it.
Craft references live in /home/greg/dev/muse-writer/craft/ — cite them
when teaching, don't paraphrase from memory.
```

Project-specific material (canon, voice references, scene inventories, style sheets) stays in the project. This directory holds only what transfers between books.

## Contents

| File | What it is |
|------|------------|
| `constitution.md` | The muse's operating rules — modes, behavior, teaching, promotion rule |
| `craft/drafting.md` | First-draft practices — momentum, permission, when not to edit |
| `craft/scene.md` | Scene structure — scene/sequel, turns, entering late |
| `craft/pov.md` | Point of view — psychic distance, filter words, head discipline |
| `craft/prose.md` | Line-level craft — concreteness, show/tell, the continuous dream |
| `craft/dialogue.md` | Dialogue — subtext, compression, tags and beats |
| `craft/pacing.md` | Pacing and exposition — scene vs. summary, earned backstory |
| `craft/revision.md` | Revision — layered passes, what to check in which order |

## Sources

The craft files distill: Dwight Swain (*Techniques of the Selling Writer*), John Gardner (*The Art of Fiction*), Ursula K. Le Guin (*Steering the Craft*), Renni Browne & Dave King (*Self-Editing for Fiction Writers*), Robert McKee (*Story*), Anne Lamott (*Bird by Bird*), Stephen King (*On Writing*), Donald Maass (*Writing the Breakout Novel*). Where authorities disagree, the file says so.
