# ZERO TO HERO — public layer (demo)

Static public site for ZERO TO HERO, a maths platform for Egyptian secondary students
(ages 15–19). Arabic in Egyptian dialect with English mathematical terms, RTL, mobile-first,
prices in EGP.

## Pages
Home (with the 1.4s opening scene), about the teacher, classes, the courses library
(7 categories, 7 filters), course detail, free lessons, pricing, sign in, sign up,
password reset, privacy, terms, refunds, and a custom 404 that reads `404 = حل غير موجود`.

## This build
Generated from the private source tree by `tools/make_publish.py`, which inlines the
stylesheet, the script, the favicon and the avatar into each page so the whole site can be
published as one flat folder. KaTeX is loaded from a CDN in this copy. Do not edit these
files by hand — edit the source and regenerate.

## Demo, plainly
Accounts are not created here. No payment is taken and no card data exists. All names,
reviews and figures are fictional. The teacher portrait is a brand avatar, not a
photograph. The teaching content is demo material, not an approved national curriculum.

## Run it
Open `index.html`, or serve the folder: `python3 -m http.server 8000`.
