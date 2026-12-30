# Dexray.ca redesign concept

Concept mockup for Dexray Robinson's personal site. This repository is a preview only. It is not the live dexray.ca site, and it has no CNAME.

Live site repository, left unchanged: https://github.com/dexrayrobinson/dexrayrobinson.github.io

## The idea

The front page hero is one blended portrait of Dexray Robinson. It is a single image, not two pictures placed side by side. The left side of the face is drawn in his Bleach Noir style: cartoon line art, blue-toned skin, long locs, glasses, a deep navy night sky, the CN Tower, and candle glow. The right side is his red hoodie halftone style: black ink dots on cream, with the red hoodie as the only colour. The face itself is continuous across the middle.

Nothing on the page labels the halves or names either art style. Visitors see one face. The left half is an invisible link to the music hub, and the right half is an invisible link to the philosophy hub. People find out what each side leads to by clicking it.

Hovering a side, or focusing it with the keyboard, adds a subtle glow on that side only and shows a pointer cursor. The image itself never splits apart. A soft gradient and a halftone-dot overlay sit on the centre seam so the night background dissolves into the cream dots instead of meeting at a hard edge.

In this preview the halves link to the local folders `music/` and `phillo/`, so the preview works on GitHub Pages. On the real domains those destinations are https://music.dexray.ca and https://phillo.dexray.ca.

## Visual language

Layout and motion still come from three inspiration picks:

- **Pick 3, Studio Loop.** A curving ribbon, and a dark page that the art can sit on.
- **Pick 9, Snapsound.** Wavy section breaks and a serif for the softer headlines.
- **Pick 10, FRA!.** Tall condensed headlines and a moving strip of words between sections.

The colour of each half comes from the art, not from those picks:

- Bleach Noir half and music hub: navy, indigo, moonlight blue, warm candle gold.
- Red hoodie half and philosophy hub: cream paper, black ink, red hoodie.

## Pages

| File | What it is |
| --- | --- |
| `index.html` | One blended portrait as the hero, with invisible left and right links, then the existing portfolio sections: services, featured clips, contact. |
| `music/index.html` | music.dexray.ca hub. Floating-over-Toronto art as the backdrop. Side-by-side player: rap catalog on the left, Suno R&B versions on the right, lyrics in the centre. Clicking a rap track loads its matching R&B slot and lyrics. |
| `phillo/index.html` | phillo.dexray.ca shell. Red hoodie portrait, empty writing slots. No essays or quotes. |

## Placeholders

- Track slots are labelled "Track 1 (rap)", "Track 1 (R&B version)", and "Lyrics appear here". No song titles, lyrics, or release dates are invented. Audio comes later.
- Philosophy writing slots are empty on purpose.
- Releases note, from the brief: music.dexray.ca is the pre-release hub and the source of the music. A release is site-first unless that project is a Bandcamp or streaming exclusive. Some projects are also released on Bandcamp: https://dexray.bandcamp.com/

## Images

Web copies live in `assets/`:

- `split-face-blended.webp` — the single blended hero portrait
- `red-hoodie-halftone.webp` — philosophy portrait
- `bleach-noir-candle.webp` — music hub artwork
- `bleach-noir-floating-wide.webp` — music hub backdrop
- `bleach-noir-candle.webp`, `bleach-noir-bedroom.webp` — music hub night studies
- `bleach-noir-rooftop.mp4` — rooftop loop, converted from the 4 MB GIF
- `bleach-noir-floating-tall.webp` — kept as a spare reference, not placed on a page

## Old drafts

The live repo's December 21 commit says it excluded music and philosophy drafts. Its branches and history only contain the portfolio files (`index.html`, `README.md`, `CNAME`, `assets/dexray.jpg`). No music or philosophy mockup was in that repo to reuse. Portfolio copy on the homepage below the split face comes from the current dexray.ca portfolio.
