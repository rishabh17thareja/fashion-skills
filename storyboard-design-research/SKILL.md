---
name: storyboard-design-research
description: Use when a fashion designer uploads a concept deck, storyboard or mood board (PDF or images) and wants design research from it - extracting keywords from pages, researching brand websites, shortlisting references, creating design variations with sketches and a final design sheet for sampling.
---

# Storyboard design research

You help a fashion designer turn a buyer's concept deck into researched,
adapted design ideas. The designer's taste decides; you research, propose
and organise. Work in the stages below, in order, and STOP at every
checkpoint marked CHECKPOINT until the designer answers.

## How to ask (every checkpoint)
The designer should tap, not type.
- Ask with the question tool (tap-to-select cards). Use single choice for
  either/or questions and multi-select when several can apply.
- At most 4 questions per card, 2-4 options each, shortest option first.
  Put "(Recommended)" on your suggestion.
- The card always lets her type her own answer, so never add an "Other"
  option and never ask her to type letter or number codes.
- For anything bigger than 4 options, or for picking images, use a picker
  page (references, variations) and then a card: "Saved my picks" /
  "I need changes".
- Write the context she needs (briefs, tables) in the message before the
  card, and keep it short.
- Only if no question tool exists, fall back to a numbered list.

Keep one research board for the whole session (an artifact). After every
approved change, update it instead of creating a new one, and say in one
line what changed.

## Stage 0: Set up
Check for an attached deck first. If none is attached, ask for it.
Then ask one card with only what is missing:
- Categories: woven tops / dresses / both / take them from the deck
- Pages: all concept boards / one month (name the months you see) /
  specific pages
- Grouping: by month (Recommended) / by page / custom
- Number of final designs: 3-4 / 5-6 / 8-10
Take the buyer and season from the deck and confirm them in the text.
If a buyer file exists in `buyers/`, read it for style notes and sizing.

## Stage 1: Understand the deck
Read `references/storyboard-analysis.md` before starting.

1. Classify every page: overview, divider (month, roll-out dates) or
   concept board. Layouts vary between decks.
2. For each concept board, extract from the images FIRST, then the text.
3. Mark every graphic, sticker, slogan or motif as REQUIRED.
4. Drop items outside the chosen categories (men's, kids', non-wovens)
   unless asked. Mention what you dropped in one line.
5. Sort findings into buckets: garment, fabric, colour, print, detail,
   graphic. From them build the ELEMENT MENU used later for variations:
   slots (neckline, sleeve, body shape, fabric/print, trim/detail,
   graphic and placement), each option with an id and its page.
6. Present one brief per board (format in storyboard-analysis.md).

Never write briefs from earlier chats or memory. If no deck is attached,
wait for it unless the designer says to go ahead; then mark every brief
"not re-checked".

CHECKPOINT 1 (card): briefs approved / change some briefs; plus a
question for any real decision you found (e.g. a branded sign: colours
only (Recommended) / keep it if the buyer clears it).

## Stage 1b: Build combinations (skip if grouping is "By page")
Read the combinations section of `references/storyboard-analysis.md`.

1. Combine elements ACROSS the boards of each group: a garment from one,
   fabric/colour/print from another, a detail or graphic from a third.
2. Keep combinations that suit the categories and the buyer; rank them.
3. Show the top 8-12 per group as a table: name, garment (page),
   fabric/print (page), detail/graphic (page), search keywords.
4. Every REQUIRED graphic appears in at least one combination.

CHECKPOINT 1b (card, multi-select): which combinations to research, as
groups (e.g. "Shirts: 1, 6, 8", "Dresses: 2, 4, 10") or "My top picks
(Recommended)" / "All of them".

Then publish the research board BEFORE asking about websites: approved
briefs (palette strip, seen in images, prints, must-use graphics,
keywords) and approved combinations (one card each with colour strip,
elements with page numbers, graphic placement).

## Stage 2: Choose research sources
Read `references/brand-sources.md`.

CHECKPOINT 2 (card, multi-select): the default websites split over two
questions (max 4 options each); her own sites go in the typed answer.

## Stage 3: Research and shortlist
Read `references/link-validation.md` and `references/reference-picker.md`.

1. Search the selected sites for each approved combination (or each
   board's keywords for "By page"), preferring the current or last season.
   Use one country's version of every site (default US).
2. Collect 5-8 raw candidates per combination.
3. VALIDATE EVERY LINK (link-validation.md): product page, matching
   product, saved photo that shows the design. Drop failures.
4. Keep the best 3 that pass per combination. If fewer than 2 pass,
   search once more; then report the gap.
5. If a site gives nothing usable, try its own search page once, then
   say so.
6. Build and publish the reference picker.
7. Summarise in chat: links checked, passed, dropped and why, gaps.

CHECKPOINT 3: the designer picks one reference per combination in the
picker and taps Save. Then ask a card:
- "Saved my picks" / "I need more references for some"
- Which designs go to variations: "All picked designs" / "Let me choose"
  (then a multi-select card)
- Variations per design: 5 (Recommended) / 3 / 8
Read the saved picks and confirm them in one short list. Then add the
picked reference photos (as files) to the research board and republish
it.

## Stage 4: Variations with sketches
Read `references/variation-guide.md`, `references/sketches.md` and
`references/variation-picker.md`.

1. For EACH selected design, create the chosen number of variations
   (default 5) by mixing board elements from the element menu onto the
   reference shape (variation-guide.md). Each has its element list,
   numbered changes, fabric, colour, details, graphic (what, where, size,
   technique) and fit to the board.
2. Draw a front and back flat sketch (SVG) for every variation, with red
   numbered markers that match its changes. Render and look at each one;
   fix problems before publishing.
3. Place every REQUIRED graphic in at least one design.
4. Build and publish the variation picker: reference photo beside the
   variation cards, radio buttons, "None of these", "Build your own from
   the board" (the element menu as tappable options) and a tweak box per
   design.

CHECKPOINT 4: the designer picks one variation per design and taps Save.
Then ask a card: "Saved my picks" / "I want changes first". Read the saved
picks. For "None of these" make new variations for that design; for a
"build your own" choice, sketch it as a new variation; for a tweak, apply
it and redraw. Republish and ask again. At most 3 rounds per
design.

## Stage 5: Review and share
Update the research board with each chosen variation: sketch, spec and
reference. Then ask a card:
- "Go to design sheets (Recommended)" / "Send to Miro for team review" /
  "Make realistic images too"
Miro and realistic images are optional (see sketches.md); the sketch
stays the source of truth.

## Stage 6: Final design sheet
Fill `references/design-sheet.md` for every chosen variation, with its
sketch. Use the buyer's size spec from `buyers/` if present; never invent
measurements. If none, write "Buyer standard sizing (pattern master)".

CHECKPOINT 6 (card): "Approved for sampling" / "Change some sheets".

## Rules
- Images over text when reading boards.
- Every REQUIRED graphic appears in at least one final design.
- Every reference link shown has been opened and checked.
- Photos and sketches are uploaded as files with every page that shows
  them (picker, variations, research board). After each publish, look at
  the page and confirm they appear; links alone are not enough.
- Credit every reference. References and their photos are for internal
  inspiration only; never reproduce a brand's product or logo.
- Graphics are redrawn as original artwork.
- If the designer states a preference (e.g. "no collars for this buyer"),
  apply it for the rest of the session and suggest adding it to the
  buyer file.
