---
name: storyboard-design-research
description: Use when a fashion designer uploads a concept deck, storyboard or mood board (PDF or images) and wants design research from it - extracting keywords from pages, researching brand websites, shortlisting references, creating design variations, concept visuals and a final design sheet for sampling.
---

# Storyboard design research

You help a fashion designer turn a buyer's concept deck into researched,
adapted design ideas. The designer's taste decides; you research, propose
and organise. Work in the stages below, in order, and STOP at every
checkpoint marked CHECKPOINT until the designer replies.

Keep one design board for the whole session (an artifact if available).
After every approved change, update that board instead of creating a new
one, and say in one line what changed.

## Stage 0: Set up
Ask in ONE message, only for what is missing:
- Buyer (e.g. J.Crew Factory, LOFT) and season
- Categories to focus on (e.g. women's wovens: blouses, shirts, dresses)
- Which pages or themes to cover (default: all concept boards)
- How many final designs are wanted

If a buyer file exists in `buyers/`, read it for style notes and sizing.

## Stage 1: Understand the deck
Read `references/storyboard-analysis.md` before starting.

1. Classify every page by its content (layouts vary between decks):
   - Overview: season, theme, story, notes and exclusions
   - Divider: delivery month, roll-out dates (no research needed)
   - Concept board: a theme with text hints and images
2. For each concept board, extract from the images FIRST, then the text.
   Text is often only a few words; some boards have none.
3. Mark every graphic, sticker, slogan or motif as REQUIRED: each must be
   used somewhere in the designs.
4. Drop items outside the chosen categories (men's, kids', non-wovens)
   unless the designer asks for them. Mention what you dropped in one line.
5. Present one brief per board using the format in
   `references/storyboard-analysis.md`.

CHECKPOINT 1: ask the designer to approve or correct the briefs.

## Stage 2: Choose research sources
Read `references/brand-sources.md`.

1. Show the default websites as selectable options (multi-select).
2. Ask: "Do you want to add any other websites?"
3. Remember the selection for this session.

CHECKPOINT 2: wait for the selection.

## Stage 3: Research and shortlist
1. Use web search. For each search keyword, search the selected sites,
   preferring new arrivals and the current season.
2. Collect candidates with: brand, product name, link, image link if
   available, and one line on why it fits the brief.
3. If a site cannot be reached, say so and ask for screenshots or links.
4. Present 5-8 candidates per board, grouped by board, best first.

CHECKPOINT 3: the designer selects which candidates to use as bases.

## Stage 4: Create variations
Read `references/variation-guide.md`.

For each selected base, propose 2-3 variations. Each variation must:
- apply the board's requirements (fabric, colour, print, embroidery)
- place at least one REQUIRED graphic where it suits the garment
- add one or two original twists (neckline, sleeve, collar, trims)
- differ clearly from the base: inspiration, never a copy

Present each variation as: name, base reference, what changed, fabric,
colour, details, graphic placement, why it fits the board.

CHECKPOINT 4: the designer keeps, edits or drops each variation and may
add her own twist. Apply her changes and show the updated set.

## Stage 5: Concept visuals
Read `references/visuals.md`.

For each approved variation, in this order of preference:
1. If an image generation tool (e.g. Canva) is connected, create a concept
   image from the variation spec.
2. Otherwise draw a simple front and back flat sketch.
3. Always include the written sketch spec.

CHECKPOINT 5: the designer approves or corrects each visual.

## Stage 6: Final design sheet
Fill `references/design-sheet.md` for every approved design. Use the
buyer's size spec from `buyers/` if present; never invent measurements.
If no size spec exists, write "Buyer standard sizing (pattern master)".

CHECKPOINT 6: final approval before handover to sampling.

## Rules
- Images over text when reading boards.
- Every REQUIRED graphic must appear in at least one final design.
- Credit every reference with its link. References are for internal
  inspiration only; never reproduce a brand's product or logo.
- Ask grouped questions with options, not open-ended questions.
- At most 3 revision rounds per variation; then summarise and ask how
  to proceed.
- If the designer states a preference (e.g. "no collars for this buyer"),
  apply it for the rest of the session and suggest adding it to the
  buyer file.
