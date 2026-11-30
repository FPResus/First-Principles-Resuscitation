---
title: Writing guide
---

Notes for writing entries. This `_guide` folder and the `templates` folder stay off the website, but anyone who can see the GitHub repository can read them.

## Adding an entry

1. Create a note inside the chapter folder it belongs to, named the way you'd link to it (for example `Plateau pressure`).
2. Run **Templates: Insert template** and pick **Entry** to get the standard layout.
3. Fill in the properties at the top:
   - `status`: Draft, Studying, Needs review or Confident
   - `section`: an optional group inside the chapter, such as "Mechanical ventilation"
   - `tags`: topic words, such as ventilation or ards
   - `learned-from`: the lecture, chapter or call that taught you this. Keep anything that could identify a patient out of it.
   - `reviewed`: the date you last reviewed it
4. If the entry has practice questions, add two lines for it to [[Question bank]]:

```
### [[Plateau pressure]]
![[Plateau pressure#Practice questions]]
```

## Adding a chapter

Make a new folder, then a note called `index` inside it with a `title` and `description` property. Add a link to it in the Chapters list on the home page (`index.md` at the top of the vault).

## Formatting

| To get | Type |
|---|---|
| Link to another entry | `[[Driving pressure]]` or `[[Driving pressure\|ΔP]]` |
| Link to a heading | `[[Driving pressure#Worked example]]` |
| Key points box | `> [!summary] Key points` |
| Clinical pearl box | `> [!pearl] Title` |
| Caution box | `> [!caution] Title` |
| Mnemonic box | `> [!mnemonic] Title` |
| Question with a hidden answer | `> [!question] Question 1`, then a separate `> [!success]- Answer` box |
| Highlight | `==text==` |
| Subscript or superscript | `O₂`, `H⁺` (copy these), or `P<sub>plat</sub>`, `Ca<sup>2+</sup>` |
| Formula on its own line | `$$ \text{MAP} = \text{DBP} + \frac{\text{SBP} - \text{DBP}}{3} $$` |
| Citation | `[^1]` in the text, and `[^1]: Reference` under References |
| Image | Drag it into the note; it is saved in `assets` |

Links to entries you haven't written yet show dashed on the website, as a reminder to write them.

## Publishing

Commit and push your changes to GitHub (GitHub Desktop, or the Obsidian Git plugin). The site rebuilds on its own in about two minutes.
