# Redesign notes

December 2026. A design pass over all 19 pages, in both languages. Content, page order and features stayed the same.

## Audit of the previous version

**Colour and surfaces**
- Every inner page header had two decorative circles (blue and yellow) in the corner
- Results chart bars used a yellow to blue gradient, all the same, so no year stood out
- Video cards had generated artwork: gradients, big yellow circles, stripes
- Event cards were solid blue, navy or yellow blocks with a huge date number
- Yellow was used for tags, stats, chips, buttons and highlights at once, so it signalled nothing

**Type**
- Four font families (Bricolage Grotesque, Figtree, Kalam, Noto Sans Devanagari), while the Marathi heading font was referenced but never loaded
- Headings at weight 800 with negative tracking
- Uppercase tracked labels: "ABOUT US", "WELCOME", table headers

**Icons and copy**
- Text glyphs used as icons: ✉ ▾ ☰ ▶ ✕ ✍️
- "Click Here to Watch All News & Events..." and repeated "Read more →"
- "|| A Hearty Welcome ||" used as both the hero kicker and a section heading

**Components and motion**
- Everything shaped as a pill: tags, tabs, chips, search, buttons
- Cards tilted in 3D with a glare on hover and lifted on hover
- The notebook bobbed forever, stat numbers counted up, every page faded in

## Direction

- **Product:** the site of a school trust in Ratnagiri founded in 1902, for parents checking admissions, students checking results, and alumni
- **Character:** steady, warm, exact, like a well-kept school register
- **World:** the school exercise book and ledger: ruled paper, fountain-pen blue ink, one stroke of yellow highlighter
- **Moments:** the 3D notebook in the hero, and the results chart with only the latest year in blue
- **Signature:** years set in a left "register margin" column (history timeline, event cards)

## What changed

- **Colour:** warm paper ramp (`#f7f4ee` background, `#fdfbf7` surface, `#1f1b16` ink), one accent `#1f3f9a`, yellow `#f5c518` only on the notebook band and the admissions note. Blobs, fake video art and colour-block event cards removed.
- **Type:** Noto Serif + Noto Sans in Latin and Devanagari, Kalam only for handwriting inside the notebook. Weights 400 to 600. Sentence case everywhere.
- **Text:** body text justified in both languages (hyphenation only for English) and running the full window width. Short lines such as headers, labels and addresses stay left aligned.
- **Icons:** one line-icon set at 16px with a 1.5 stroke.
- **Copy:** "All news and events", contact names out of all caps, the duplicate welcome heading is now "Videos". Each change made in both languages.
- **Details:** underline tabs, quiet figures in place of chips, 8 to 12px radii, sentence-case table headers.
- **Signature:** the history timeline puts years in a margin column, and event cards are ruled exercise-book pages with the date in ink.
- **Motion:** no card tilt, glare, bobbing or count-up. The notebook still follows the pointer slightly and opens page by page. Respects `prefers-reduced-motion`.
