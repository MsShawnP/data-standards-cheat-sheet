Never write secrets, tokens, or passwords into tracked files, READMEs, or commit messages — use environment variables and secret stores only.

# data-standards-cheat-sheet — Project Context for Claude

## Serif display sizes — documented deviation

`styles.css` uses the Lailara type-scale steps for the brand name (26px) and
`h2` (22px). Two headings deviate, deliberately:

| Selector | Size | Nearest DS token | Status |
|---|---|---|---|
| `h1` (:158) | 36px | Section title 22px / Headline number 64px | **Deviation.** Single-page document title. 22px does not carry the page head; 64px is the headline-*number* step and is far too large for a text title. |
| `h3` (:272) | 18px | Section title mobile 18px | **Deviation.** Subordinate to the 22px `h2`; matches the DS "card / sub-section head" 18–20 role. Promoting it to 22px would collapse the h2/h3 level. |

The 640px block steps these to 28px and 16px respectively, so both do carry
mobile values. The frame's `.ll-*` display classes are not available here —
this page does not vendor `lailara-frame.css`.

Do not "fix" these to tokens mechanically.
