# AGENTS.md

Naren's second brain: a Zettelkasten-style vault that agents maintain as a wiki. Each ingest or
query should leave it better linked and less duplicated.

- Read `content/people/Naren.md` before answering or writing. It says who Naren is, what he is
  learning, and how he wants answers.
- Read `RULES.md` before you create, classify, promote or move a note. It is the source of truth
  for the four note types (`permanent`, `literature`, `research`, `journal`), where each lives,
  the promotion rule and the frontmatter. When unsure, pick the lower type: `literature` or
  `research`, not `permanent`.
- `templates/NOTE_TEMPLATE.md` predates the `type` field and the voice rules below. Use the
  frontmatter in `RULES.md` and skip its Overview / Key Concepts headings.

## Source and wiki layers

- Source layer: `content/media/...`, imported highlights, transcripts, recordings, URLs. This is
  evidence. Keep its provenance (URL, author, date, timestamps, page refs) and don't rewrite it
  into evergreen prose in place.
- Wiki layer: `content/domains/...`, `content/people/...`, `content/research/...`,
  `content/journal/...`. Agents create and update these during ingest, synthesis and cleanup.
- Keep an existing note's type when you edit it. Promote by writing a new permanent note that
  links back, never by renaming the source note. Move large sets of notes only when asked.

## Inbox

- Inbox = open GitHub issues on `naren-m/literature-notes`. One issue = one capture: a URL,
  pasted text, or both.
- "Add to inbox: <url or text>" in any session = open one such issue. Title: a few words or the
  URL. Body: the URL and/or text, verbatim. Don't ingest it then. The daily compile does that.
- The daily compile (2:42 am Pacific) ingests each open issue with the Ingest workflow, then opens
  one PR whose body has `Closes #N` for each issue, so issues close on merge.
- Can't fetch a URL (network policy, login wall, video with no transcript)? Comment on the issue
  with the reason and leave it open. Don't invent content.

## Workflows

Log each one in `content/journal/YYYY-MM-DD.md` with a parseable heading:
`## [YYYY-MM-DD] ingest | Source`, `query | Topic`, `lint | Scope`, `schema | Scope` or
`maintenance | Scope`.

- **Ingest** a source: classify it with `RULES.md`. Write or update the literature, research or
  journal note first. Then update existing permanent notes, and create a new one only for a
  durable idea rewritten in Naren's words. Link source and distilled note both ways.
- **Query** the vault: search before reading broad folders (see Finding notes). Ground answers in
  note files and cite their paths or wikilinks. If the answer is reusable synthesis, ask whether
  to file it, unless Naren already asked to update the vault. Chat-only synthesis is not stored
  knowledge.
- **Lint** the vault: look for near-duplicate concept notes, source-bound notes promoted to
  permanent, orphans, broken wikilinks, missing provenance, stale or contradicting claims, and
  concepts mentioned often that lack their own note.

## Writing voice

Notes are written in Naren's voice, not generic LLM prose.

- Use the repo skills: `.claude/skills/sutra-writing` for notes and documents,
  `.claude/skills/talk-like-naren` for replies. They are copied from `naren-m/skills`
  (`.claude/skills/SOURCE.md`). Edit them there.
- Prerequisites first. If a statement depends on an idea the vault has no note for, write that
  note first, then link to it. Build understanding bottom-up.
- A reader should get each point without reading a paragraph for it.
- Concept notes are sutra-style: the fewest words that carry the idea, one line per idea, each
  line worth remembering. Lead with the essence (`Nāda = Prāṇa + Agni.`, `One that sustains.
  What does it sustain? Balance in the creation.`), not a hedged dictionary definition.
- Article-style notes stay articles, but read like an engineer talking to a friend: short
  sentences, direct opinions, concrete examples.
- Keep Telugu/Sanskrit verses, verse references, open questions and TODOs verbatim.
- Robotic filler to strip: "In practical terms", "This matters because", "It is important to
  note", "Examples include", "Its meaning depends on", "rule of thumb", Overview / Core Concept /
  Key Takeaways sections, and `[[Link]] - one-line description` lists.
- When cleaning a note, keep it short and sharp. Don't flatten it into encyclopedic prose.

## Links and backlinks

`tools/check_backlinks.py` resolves a `[[wikilink]]` by filename stem, frontmatter `title`, or
path suffix (`[[sanskrit-etymology/Rambha]]`), case-insensitively, with `_` read as a space. A
link that matches no note is unresolved. One that matches two or more notes is ambiguous.

- Link to a note that exists, by its real name: `[[Apsaras]]`, not `[[apsara]]`. Use
  `[[Target|display text]]` for different wording. If a concept needs a note, create it or list
  it during lint. Placeholder links count as broken.
- Give every new note at least one inbound link from a related note. Its own outbound links
  don't count. Add the reciprocal link on the target when the link carries a real relationship.
- Keep filename stems and titles unique, because a duplicate makes every link to it ambiguous.
  If two must exist, link by path.
- Move or rename with `git mv`. Moving between folders: keep the stem so links still resolve.
  Renaming: update every `[[Old Name`, old `title`, `related:` entry and `Old_Name.md` link.
  Merging or deleting: repoint inbound links to the surviving note first.
- Run `make backlink-check` before and after a change. Unresolved and ambiguous counts must not
  rise, and permanent-note orphans stay at 0. `make backlink-report` lists each problem.
- The pre-commit hook (`make install-hooks`) runs the strict check on staged files. Set
  `SKIP_BACKLINK_CHECK=1` only when Naren asks.

## Finding notes

Cheapest first:

1. `INDEX.md`: every note, one line each, the note's first line as its hook. The GitHub Action
   rebuilds it on push to `main`. Run `make index` locally after adding, renaming or deleting notes.
2. Map pages, hand-written and grouped by idea: `content/domains/computer-science/README.md`,
   `content/domains/humanities/sanskrit-literature/README.md`, `content/media/README.md`.
   Add a new note to its map page when it belongs to a mapped area, and give it `tags`.
3. Search: `make search q="<words>"`, or `python3 tools/search_notes.py <words>` with
   `--tag`, `--type`, `--limit N`.

A note's first line is its hook in the index: make it the essence, not a definition or a link
list. `graphify query "<question>"` works when a local `graphify-out/` exists. It is not checked in.
