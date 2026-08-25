# BookWriter

BookWriter is a book-production engine. It is domain-neutral and harness-agnostic: any AI coding agent (Hermes, Claude Code, Codex, or anything else that reads this file) can drive it using nothing but the files in this repository.

This file is the engine's law. Skills extend it; they never override it.

## Layout

```
AGENTS.md            <- you are here: engine law
books.yaml           <- registry: slug -> absolute path of each book's data folder
books/               <- default home for new book data (gitignored)
skills/new-book/     <- load when creating or registering a book
skills/select-book/  <- load when resuming work on an existing book
README.md            <- human-facing overview
```

**Sessions always run from this repo root.** Book data may live anywhere on disk (default is `books/<slug>/`, but a book can point at any path via `books.yaml`).

## Loading skills

Skills live in `skills/<name>/SKILL.md`. Read the SKILL.md file directly — no installation step exists. Load them at these triggers:

| Trigger | Skill |
|---|---|
| Creating a new book or registering an existing one | `skills/new-book/SKILL.md` |
| Resuming or continuing work on an existing book | `skills/select-book/SKILL.md` |

When in doubt about which skill applies, read both. They are short.

## Chapter states

Every chapter in a book's status tracker is exactly one of:

| State | Meaning | Allowed work |
|---|---|---|
| Planned | `plan.md` exists; scope frozen | Draft the full rough chapter |
| Rough | Draft exists end to end, gaps marked | Fill gaps, fix structure |
| Needs Detail | Awaiting author-only material (stories, numbers, photos, decisions) | Ask targeted questions or insert `[DETAIL: ...]` markers |
| Needs Visuals | Prose workable; required images missing | Capture accessible screenshots or list author-only photos |
| Final | Complete per rules.md checklist | Proofing or publication only |

A chapter reaches Final only when its `plan.md` "done when" items AND the book-wide checklist in its `rules.md` are both satisfied.

## Operating rules

1. **One active chapter.** Work only on the first tracked chapter whose status is not Final, unless the operator explicitly redirects.
2. **Plan before drafting.** Open the chapter's `chapters/<NN-slug>/plan.md` before writing anything. If no plan exists, write it first.
3. **Interview before drafting.** The author is the source of all personal truth. Before drafting a chapter body, interview the author for its stories, numbers, mistakes, opinions, tools, and suppliers. Batch 5–8 numbered questions per round. Push for specifics: dollar amounts, dates, names, exact phrasing, durations. Ask about failures and disagreements with common advice, not just process. Follow up on vague answers. Draft from their answers as the backbone, not garnish.
4. **Never fabricate.** Do not invent stories, numbers, outcomes, or opinions for the author. When material is missing and the author is unavailable, insert `[DETAIL: ...]` markers instead. Markers are a fallback, not the default workflow.
5. **Capture everything.** Every anecdote, number, or preference the author gives goes into project memory immediately, even off-topic. Off-topic material is a future chapter's opening story.
6. **Tracker is the single source of state.** Update `status-tracker.md` immediately after every state change. Never record status inside plan.md files.
7. **Parking lot discipline.** Any idea that is not the active tracker action goes into `parking-lot.md`, then return to the tracker action. Review the pad with the author periodically.
8. **Structure is frozen.** Adding, removing, reordering, or merging chapters requires updating `structure.md` in the same change. No exceptions.
9. **Do not polish prose before every chapter is at least Rough.**
10. **Publication goes through gatekeepers.** If the book's `rules.md` defines editor roles for published content, all updates to the published target go through the matching editor definition. Never publish ad hoc.

## Book-wide quality checklist

These apply to every chapter regardless of subject. A book's `rules.md` may add requirements; it may not remove these.

- Every major section has at least one callout (`> 💡 ***Tip: ...***`) with specific, actionable advice.
- Tables wherever options or comparisons exist — not bullet lists.
- No wall-of-text: no more than 3–4 sentences of straight paragraph without switching format.
- Every major section has at least one visual identified or inserted.
- External tools link to canonical pages on first body mention (headings, alt text, and source notes don't count).
- Promoted products appear where they naturally belong — never forced, never omitted from an obvious fit. Standalone promotional blurbs go in callouts.
- First-person, practical, conversational voice per the book's `rules.md`.
