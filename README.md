# Dexray.ca redesign concept

Concept mockup for Dexray Robinson's personal site. This repository is a preview only. It is not the live dexray.ca site, and it has no CNAME.

Live site repository, left unchanged: https://github.com/dexrayrobinson/dexrayrobinson.github.io

## The idea

The front page is a single full-viewport screen showing one portrait of Dexray Robinson, with a slim navigation bar. It does not scroll. The portrait is his own face restyled in one image: on the left, a painted navy night style with stars; on the right, black halftone ink on cream with a red hoodie. The same face transitions gradually between the two styles, with no seam. The page background continues the starry navy on the far left and the dotted cream on the far right. On mobile, the full face stays centred.

The portfolio sections that previously sat below the portrait (about, word strip, services, work and contact) are now on the philosophy page.

Nothing on the page labels the halves or names either art style. Visitors see one face. The left half is an invisible link to the music hub, and the right half is an invisible link to the philosophy hub. People find out what each side leads to by clicking it.

Hovering a side, or focusing it with the keyboard, adds a subtle glow on that side only and shows a pointer cursor. The image itself never splits apart.

In this preview the halves link to the local folders `music/` and `phillo/`, so the preview works on GitHub Pages. On the real domains those destinations are https://music.dexray.ca and https://phillo.dexray.ca.

## Visual language

Layout and motion still come from three inspiration picks:

- **Pick 3, Studio Loop.** A curving ribbon, and a dark page that the art can sit on.
- **Pick 9, Snapsound.** Wavy section breaks and a serif for the softer headlines.
- **Pick 10, FRA!.** Tall condensed headlines and a moving strip of words between sections.

The colour of each half comes from the art, not from those picks:

- Bleach Noir half and music hub: navy, indigo, moonlight blue, warm gold.
- Red hoodie half and philosophy hub: cream paper, black ink, red hoodie.

## Pages

| File | What it is |
| --- | --- |
| `index.html` | Full-viewport portrait and slim navigation, with invisible left and right links. |
| `music/index.html` | music.dexray.ca hub. Floating-over-Toronto art as the backdrop. Side-by-side player: rap catalog on the left, Suno R&B versions on the right, lyrics in the centre. Clicking a rap track loads its matching R&B slot and lyrics. |
| `phillo/index.html` | phillo.dexray.ca shell. Red hoodie portrait, empty writing slots, and the portfolio sections: about, services, featured clips, contact. No essays or quotes. |

## Placeholders

- Track slots are labelled "Track 1 (rap)", "Track 1 (R&B version)", and "Lyrics appear here". No song titles, lyrics, or release dates are invented. Audio comes later.
- Philosophy writing slots are empty on purpose.
- Releases note, from the brief: music.dexray.ca is the pre-release hub and the source of the music. A release is site-first unless that project is a Bandcamp or streaming exclusive. Some projects are also released on Bandcamp: https://dexray.bandcamp.com/

## Images

Web copies live in `assets/`:

- `dexray-portrait.webp` — the single front-page portrait
- `dexray-backdrop.webp` — background texture extending the portrait at wide and mobile sizes
- `red-hoodie-halftone.webp` — philosophy portrait
- `bleach-noir-floating-wide.webp` — music hub backdrop
- `bleach-noir-bedroom.webp` — music hub night study
- `bleach-noir-rooftop.mp4` — rooftop loop, converted from the 4 MB GIF
- `bleach-noir-floating-tall.webp` — kept as a spare reference, not placed on a page

## Old drafts

The live repo's December 21 commit says it excluded music and philosophy drafts. Its branches and history only contain the portfolio files (`index.html`, `README.md`, `CNAME`, `assets/dexray.jpg`). No music or philosophy mockup was in that repo to reuse. Portfolio copy on the philosophy page comes from the current dexray.ca portfolio.
