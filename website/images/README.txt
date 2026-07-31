Photos on the site right now
=============================

Kota Stone (blue-kota-stone-1000x1000.jpg) is now a real photo of your
own installation — nice, that's the strongest image on the site.

The marble, granite and sandstone photos are still free-license stock
(see CREDITS.txt) standing in for hero, about, product cards and gallery.
They look like real marble/granite/sandstone, but they are NOT photos of
Anchliya Granite and Marbles' own slabs or premises. Swap them for your
own photography as soon as you can — it's the single biggest remaining
upgrade to this site's credibility.

Priority swap order:
1. Product category photos (marble-white.jpg, marble-black.jpg,
   granite-grey.jpg, sandstone.jpg) — close-ups with veining/speckle
   visible read best, landscape crop, 1000px+ wide.
2. Gallery — add a few more "in application" shots like the Kota stone
   one (installed flooring, countertops, facades, staircases); these
   sell better than raw slab photos.
3. About section — a photo of your actual unit/yard at G-1, RIICO
   Industrial Area, Chittorgarh, or your team/equipment in action.

How to wire a new photo in:
- Save the file here as images/your-file.jpg
- In index.html, find the <div class="photo">...<img src="images/...">
  block you want to replace and swap the src attribute — the surrounding
  card/box CSS (sizing, rounded corners, shadow) applies automatically
  since it targets the parent .photo container.
- Keep individual photos under ~300KB (compress/resize) so the page
  stays fast on mobile data. On a Mac you can do this from Terminal:
    sips --resampleWidth 1000 -s formatOptions 65 yourphoto.jpg --out yourphoto.jpg
