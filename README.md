# Savvy Dental Clinics — website preview (stood down)

A bilingual preview (English at `/`, Arabic at `/ar`) for Savvy Dental Clinics, Al Wurud, Riyadh. The build has stood down; this file records what the repository holds so the next person to open it starts from Savvy's own values.

The README this replaces belonged to a different clinic in Fujairah — its address, coordinates, place ID, phones, hours and Instagram — inherited from a copied working tree. None of those values belong to this clinic and none of them are used here.

## Values in this repository

| Fact | Value used | Where it came from |
| --- | --- | --- |
| Name | Savvy Dental Clinics | The clinic's Google listing |
| District and city | Al Wurud, Riyadh | Google listing |
| Address | Al Urubah Road, Al Wurud, Riyadh 12252 | Google listing address field |
| Phone | +966 9200 05796 (920005796) | Google listing phone field; a unified Saudi number |
| WhatsApp | wa.me/966539004407 | The number the build's WhatsApp button uses |
| Google place ID | ChIJcUjZQN0CLz4RtQivf81A-Dg | Google listing, as carried by this build |
| Map embed coordinate | 24.7197528, 46.6885414 | Carried by this build's map iframe |
| Hours | 10:00–22:00, with 10:00–18:00 and 10:00–19:00 on the shorter days | Google listing hours panel, as carried by this build |
| Instagram | instagram.com/savvydental_riyadh | The clinic's own profile |

Google Maps place: <https://www.google.com/maps/place/?q=place_id:ChIJcUjZQN0CLz4RtQivf81A-Dg>

## What to re-check before reusing this tree

- **The place ID and the coordinate.** Both came from this build rather than from a fresh read of the listing, and the file they arrived in was another clinic's. Open Savvy's listing, confirm the place ID, and pin the map from the listing's own coordinates. Record the date you read them.
- **The hours.** Confirm the exact split of the shorter days against the listing before the page goes back up.
- **The map pin itself.** The embed is coordinate-pinned, which is the right form, but the pin's own label has not been read in a browser on this build.

## Build notes

- The CDN in front of GitHub Pages caches by path: change a CSS, JS or image file and rename it, or the old bytes stay live.
- Arabic route rules used across these builds: Arabic-Indic numerals in prose, Latin digits only for phone numbers and plus codes, and every numeral run inside a `.nw` span.
