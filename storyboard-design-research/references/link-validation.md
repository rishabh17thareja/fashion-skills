# Validating reference links

Every link shown to the designer must pass these checks. Do them before
showing anything. Work in a folder of its own, e.g. `refs/`.

## 1. Open the page
Open each candidate link with the web fetch tool. Ask it for:
- page type: single product page, category or search listing, homepage,
  error / not found, or something else
- product name and brand as shown on the page
- price and currency, and whether it is in stock
- season or "new" label, if shown
- the main product image URL (the og:image, or the first large product
  photo)

## 2. Pass or fail
Fail (drop it) if any of these is true:
- it is a homepage, category, search or listing page
- it shows "not found", an error, or a different product
- the link redirected somewhere else (another product, the homepage,
  another country's home page)
- the product name does not match what you searched for
- there is no product image URL

Mark, but keep, if it is sold out or from an older season: say so on the
card ("Sold out", "Spring 2025").

## 3. Save the photo AS A FILE
Looking at a photo is not enough: a published page cannot show images
from other websites, only image files uploaded with the page. Every
reference needs `images/<ref id>.jpg` on disk. Try in this order:

1. Download it:

       curl -sL --max-time 20 -A "Mozilla/5.0" -o images/1A.raw "<image url>"

2. If the network refuses the host: open the image URL in the browser
   tool and take a screenshot SAVED TO A FILE (e.g. a save option), then
   copy that file to `images/1A.raw`. Crop away empty margins.
3. If both fail: keep the card without a photo, note the host, and after
   the round tell the designer once which image hosts were refused (take
   the host from the image URL, e.g. images.urbndata.com,
   m.media-amazon.com, img.mytheresa.com, cdn.modaoperandi.com). She can
   allow them in Claude Settings > Capabilities > Allowed websites, then
   ask you to re-check.

Then open the file with Python (PIL). If it is not a real image, fail the
photo. Convert to JPEG, at most 1200 px on the long side, quality 85.
Count the files: the number of photos must match the number of cards
that claim a photo.

## 4. Look at the photo
Open the saved image and check it really shows the design: the right
garment type (e.g. a blouse, not a model in a coat), roughly the right
colour or print, and the detail the combination needs if it is visible.
If it does not, fail the reference.

## 5. Record
For each reference that passes, keep: id (1A, 1B…), brand, product,
price, site, link, image path, one line on why it fits, today's date as
"checked", and any mark (sold out, older season).

## Rules
- Never show an unchecked link, and never a category or homepage link.
- Never guess a product URL: use only links found by search.
- Product photos are the brands' own: use them only in the private
  picker and for internal inspiration. Never copy a product or logo.
