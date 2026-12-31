# Variation picker (Stage 4 output)

An HTML page with one section per selected design: the reference photo,
then each variation as a card with its front/back sketch, the board
elements it uses, numbered changes and spec, a radio button per card, a
"None of these: show me new variations" option, a "Build your own from
the board" section (one row of options per element slot) and a tweak
box. "Save picks for Claude" stores the choice.

## Build it
1. Copy `assets/variation-picker.html` to `variations/index.html`. Put the
   picked reference photos in `variations/images/` and the sketches in
   `variations/sketches/<variation id>.svg`.
2. Replace the JSON inside `<script id="data">` (keep the tag):

       {"title":"<buyer> <season> <month> variations","subtitle":"",
        "elements":[
          {"slot":"Neckline","options":[
            {"id":"N1","label":"Ruffled stand collar","page":"3"},
            {"id":"N2","label":"Scarf-tie neck","page":"4"}]},
          {"slot":"Sleeve","options":[…]},
          {"slot":"Fabric / print","options":[…]},
          {"slot":"Trim / detail","options":[…]},
          {"slot":"Graphic and placement","options":[…]}
        ],
        "designs":[
          {"id":"1","name":"Emerald mariner-stripe shirt",
           "note":"Combination 1, reference 1A",
           "ref":{"label":"1A <brand> <product>","url":"https://…",
                  "image":"images/1A.jpg"},
           "variations":[
             {"id":"1.1","name":"Shamrock band-neck shirt",
              "direction":"Close","sketch":"sketches/1.1.svg",
              "elements":["N1","G2"],
              "changes":["Band neck replaces the collar","…"],
              "fabric":"…","colour":"…","details":"…",
              "graphic":"Shamrock oval, 5 cm, embroidered, left chest",
              "why":"Mariner stripe (p4) in the lead green (p3)"}
           ]}
        ]}

   Write each `<` in the JSON as `\u003c`.
   `elements` is the board's element menu (from Stage 1), the same for
   every design; each variation lists the element ids it uses.
3. Publish as an artifact from files (index.html, every file in images/
   and sketches/, each listed in the call) with
   capabilities `{"db": {}, "downloads": {}}`. Keep it private. Republish
   the same artifact after changes.

## Reading the picks
Read `picks/variations` from the artifact's database: for each design the
choice (a variation id, or "new variations") and any tweak. If that is
not possible, ask her to tap Copy picks and paste. Then:
- "new variations": make 3 new ones for that design only
- a "build your own" choice: draw that combination as a new variation on
  the reference shape (sketch, spec, elements) and add it to the page
- a tweak: apply it, redraw the sketch, and show the updated card
After every publish, look at the page and confirm sketches and photos
show.
