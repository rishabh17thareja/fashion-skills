# Reference picker (Stage 3 output)

An HTML page where the designer sees the checked references as photo
cards, picks one per combination with a radio button, saves the picks for
Claude, and downloads the picked photos as a zip.

## Build it
1. Copy `assets/reference-picker.html` to the working folder as
   `picker/index.html`, and put the saved photos in `picker/images/`.
2. Replace the JSON inside `<script id="data">` (keep the tag):

       {"title":"J.Crew Factory Spring 2027 February references",
        "subtitle":"",
        "groups":[
          {"id":"1","name":"Chambray blouse, green collar",
           "note":"Ruffle-cuff blouse (p5) in chambray (p5), shamrock oval (p3)",
           "refs":[
             {"id":"1A","brand":"…","product":"…","price":"$…","site":"…",
              "url":"https://…","image":"images/1A.jpg",
              "why":"…","checked":"2026-12-31"}
           ]}
        ]}

   - One group per combination (or per board when grouping is "By page").
   - `image` is `images/<id>.jpg`, or "" when the photo could not be saved.
   - Put marks such as "Sold out" or "Spring 2025" in `why`.
   - Write each `<` in the JSON as `\u003c`.
3. Publish it as an artifact from files: index.html AND every file in
   images/ (list each one in the publish call; never link remote image
   URLs, they are blocked), titled like "<buyer> <season> <month> references", with the
   capabilities `{"db": {}, "downloads": {}}` so the Save and Download
   buttons work. Keep it private: it holds brand photos for internal use.
4. After publishing, look at the page (render or screenshot it) and
   confirm the photos actually show. If cards are blank, the image files
   were not uploaded: publish them and look again.
5. When references change, republish the same artifact; do not make a
   new one.

## What the buttons do
- **Save picks for Claude** writes the picks to the artifact's database
  at `picks/current`: combination, ref id, brand, product, link, image.
- **Download picked photos** saves one zip with the photos and a
  `picks.txt` list of the picks and links.
- **Copy picks** copies a plain list to paste into the chat (works
  everywhere, also where saving is not available).

## Reading the picks (next step)
When the designer says she has picked, read `picks/current` from the
picker artifact's database. If that is not possible, ask her to tap Copy
picks and paste, or attach the zip. Confirm the picks back in one short
list, then use the matching photos from `picker/images/` in Stage 4.
