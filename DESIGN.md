# Design

How Hypnosis Studio looks and why. Read this before changing anything in `web/`.

The owner chose this direction on 2026-12-02 (#161). It replaces the near-black and violet look, and the palette notes in #82.

The mockups are plain HTML; open them in a browser at 1440px and 390px wide:
[home](docs/design/home.html), [voice](docs/design/voice.html), [review](docs/design/review.html), [download](docs/design/download.html).
Cover art is in [`docs/design/covers/`](docs/design/covers/), named by goal id from `web/src/lib/data.ts`.

If a mockup and this file disagree, this file wins. Neither decides product facts: prices, delivery times, track lengths and legal wording come from `web/src/lib/`.

## Point of view

**The page is an evening.** It opens on a sunset and gets darker as you scroll, down to night. The sunset is only ever shown. The copy never mentions dusk, journeys, rooms or windows.

- **The headline asks, the programs answer.** "What would you like to change?" is followed by one short paragraph and five covers, all on the first screen at 1440×900.
- **Listening is the proof.** A visitor can press play on the first screen. We make no claims about results.
- **It sells finished programs**, like albums on a shelf, not a machine that makes them.
- **Warm, plain and unhurried.** Someone is deciding whether to trust an intimate audio product.

## Color

There is one theme. It has no light or dark variant.

### Grounds, from sky to night

| Token | Hex | Use |
| :--- | :--- | :--- |
| `sky-top` | `#7f3738` | Top of the sky |
| `sky-mid` | `#9d4340` | The sky behind all headline and intro text |
| `sky-low` | `#cf6a50` | Sky near the horizon. No text |
| `horizon` | `#ffc98a` | The bright line at the horizon. No text |
| `hill-1` | `#e08163` | First hill. Takes dark text |
| `hill-2` | `#a94c46` | Second hill |
| `hill-3` | `#873b3c` | Third hill |
| `hill-4` | `#652c30` | Fourth hill |
| `dusk` | `#4a2226` | Fifth hill, and the ground of every task screen |
| `night` | `#2c1418` | Below the hills, and the footer |

### Text and accents

| Token | Hex | Use |
| :--- | :--- | :--- |
| `cream` | `#fff0de` | Text on every ground except `hill-1` |
| `ink` | `#2c1418` | Text on `hill-1`, `lamp` and the track strips (same value as `night`) |
| `cream-muted` | `#f3d3bd` | Secondary text on `hill-4`, `dusk` and `night` only |
| `lamp` | `#ffd08a` | Primary buttons, the selected choice, the price panel, the safety notice border |
| `lamp-hover` | `#ffdda8` | Hover on `lamp` |
| `peach` | `#f2a07b` | Outlines of unselected controls on `dusk` and `night` |
| `alert` | `#ffb8a8` | Error text and error borders on `dusk` and `night` |
| `strip-1` to `strip-3` | `#f7b98f` `#f2a07b` `#ea8a68` | Tracks I to III. Track IV, the daytime one, is `lamp` |

### Measured contrast

Ratios are WCAG 2.x, calculated from the hex values. Body text needs 4.5. Large text (24px and up, or bold from 18.66px) and control borders need 3.

| Ground | `cream` | `ink` | `cream-muted` | `lamp` | `peach` | `alert` |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `sky-top` | 7.49 | no | 5.93 | 5.84 | 4.03, border only | no |
| `sky-mid` | 5.67 | no | no | 4.42, large text or fill | no | no |
| `hill-1` | no | 6.14 | no | no | no | no |
| `hill-2` | 4.93 | no | no | 3.84, fill only | no | no |
| `hill-3` | 6.90 | no | no | 5.38 | no | no |
| `hill-4` | 9.60 | no | 7.60 | 7.48 | 5.16 | 6.48 |
| `dusk` | 12.13 | no | 9.60 | 9.46 | 6.52 | 8.19 |
| `night` | 15.38 | no | 12.18 | 12.00 | 8.27 | 10.39 |
| `lamp` | no | 12.00 | no | no | no | no |
| `lamp-hover` | no | 13.24 | no | no | no | no |
| `strip-1` / `strip-2` / `strip-3` | no | 10.07 / 8.27 / 6.83 | no | no | no | no |

"No" means do not use the pair. Never fade text with opacity (`text-white/40` and the like): pick a token. Check text over the sky against the rendered pixels, because the gradient moves with the layout.

### Mapping to the shared component variables

| Variable | Token |
| :--- | :--- |
| `--background` / `--foreground` | `dusk` / `cream` |
| `--card`, `--popover` / their foregrounds | `night` / `cream` |
| `--primary` / `--primary-foreground` | `lamp` / `ink` |
| `--secondary`, `--muted`, `--accent` | `hill-4` |
| `--secondary-foreground`, `--accent-foreground` | `cream` |
| `--muted-foreground` | `cream-muted` |
| `--input`, `--border` on controls | `peach` |
| `--ring` | `cream` |
| `--destructive` / `--destructive-foreground` | `alert` / `ink` |

Divider lines are `cream` at 25%. They are decoration, so they have no contrast floor, and a divider must never be the only edge of a control. `theme-color` and the inline body background in `web/index.html` are `sky-top` and `dusk`.

## Typography

**Hanken Grotesk**, for everything. Self-host it (`@fontsource-variable/hanken-grotesk`): the site makes no third-party requests (#102). The mockups load it from Google only because they are never served. Remove Cormorant Garamond.

| Style | Size | Weight | Line height | Letter spacing |
| :--- | :--- | :--- | :--- | :--- |
| Home headline (h1) | `clamp(42px, 6.2vw, 88px)` | 500 | 0.98 | -0.035em |
| Task screen headline (h1) | `clamp(36px, 4.8vw, 66px)` | 500 | 1 | -0.035em |
| Section heading (h2) | `clamp(30px, 4vw, 46px)` | 500 | 1.08 | -0.035em |
| Hill statement (h3) | `clamp(22px, 2.9vw, 38px)` | 500 | 1.12 | -0.035em |
| Cover title | 20px | 600 | 1.2 | -0.02em |
| Intro | 19px | 400 | 1.5 | 0 |
| Body | 17px | 400 | 1.5 | 0 |
| Small | 16px | 400 | 1.5 | 0 |
| Button | 17px | 600 | 1.5 | 0 |

- 16px is the smallest size, with one exception: the footer is 15px.
- Headings use `text-wrap: balance` and sentence case. No full stop at the end.
- Paragraphs stop at about 60 characters (`max-width: 60ch`).
- No uppercase labels, no wide letter spacing, no small label above a heading, no italics for emphasis.

## Layout

- **Container:** 1240px at most, with side padding of `clamp(20px, 5vw, 64px)`. Text is left-aligned.
- **Section padding:** `clamp(48px, 6vw, 80px)` top and bottom.
- **Corners:** 6px on covers, panels and choices. Buttons are full pills. Play buttons are circles. Nothing else is rounded, except radios and the spinner. In Tailwind, replace the `borderRadius` scale so `sm`, `md`, `lg` and `xl` are all `var(--radius)`, with `--radius: 6px`. `xs` is 4px, for checkboxes.
- **Shadow:** covers only, `0 12px 26px -8px` in `night` at 65%.
- **Widths to check:** 320, 390, 720 and 1440. Nothing scrolls sideways at any of them.

### Sky and hills

- The sky runs `sky-top`, `sky-mid`, `sky-low`, `horizon`. Anchor the bright stops to the **bottom** of the sky, so text always sits on `sky-top` or `sky-mid`.
- Each hill starts with a curved edge: an SVG with `viewBox="0 0 1440 100"` and `preserveAspectRatio="none"`, `clamp(34px, 6.4vw, 92px)` tall, with `aria-hidden="true"`. The path data is in `home.html`. Neighbouring hills use different curves.
- Hills only get darker down the page. A hill never repeats or returns to a lighter one.
- Curves belong to the sky and the hills. Panels, buttons and images keep straight edges.

### Home page

1. Sky with the headline and one intro paragraph.
2. Five covers across the horizon, each with a play button, its outcome and its name. Five columns from 700px wide. Below that, two columns, with the fifth cover full width.
3. "Which one sounds like you?" and one hill per program: small cover, a statement about the person, name and outcome, and a button with the price. The cover leads with the outcome; the hill leads with the statement about the person. The name and outcome repeat there in small text, to tie the two together. The play button and the price do not repeat: play is on the cover, the price button is on the hill.
4. Night: the four tracks, the price, the safety notice, the footer.

### Task screens: goal, voice, review, waiting, download, policies

- A short sky with the headline and one sentence, one hill edge, then the task on `dusk`.
- Once a program is chosen, its cover sits beside the task: on the left on wide screens, small and at the top on phones. The goal step shows the covers as the choices. Policy pages and orders that cannot be found have no cover.
- At most one primary button per screen. Other ways out are text links. Waiting, download and policy screens need none.
- **Review:** one summary (cover, voices, tracks), then the safety notice, two separate consent checkboxes, and the price with Checkout on a `lamp` panel. There is no early-access code box (owner decision, 2026-12-02).

### Cards and lists

A filled or outlined panel means "you can choose this" or "this is the price". The safety notice is the one exception: it has a 2px `lamp` border and full-contrast text. Steps, tracks and explanations are lists. The tracks are always an ordered list, I to IV.

### Performance and Healing

These two pages are not mocked up. They use the same tokens, type and components as the home page and share one hero component. Only the time of evening changes:

- **Performance is early evening.** It uses the home page's sky, with the four performance covers on the horizon and hills from `hill-1` down.
- **Healing is later.** The same sky meets `hill-4` at the horizon, then `dusk`, then `night`. It shows The River of Renewal's cover large, not in a row. The non-medical statement sits in the hero, in `cream` at body size or larger.

Healing is darker but never colder: no blue, violet or grey. Only programs marked `available` get a cover on the horizon.

## Cover art

- Five square illustrations in flat shapes: no outlines around the scene, no gradients, no text, no people, and at most five warm colors each.
- Each shows the program's own image: linked cards, a thread through a labyrinth, a studio, an open gate, lanterns on a river.
- Covers always sit beside their program's name, so they are decorative: empty `alt`, or `aria-hidden` when inline.
- The play button sits at the bottom right. Keep anything important out of that corner.
- A new program needs a cover in the same style before it goes on the shelf.

## Controls and states

Every control a person can tap is at least **44px** tall and wide, at every screen size. Primary buttons are at least 52px tall.

| Control | Default | Hover | Selected, on or playing | Disabled |
| :--- | :--- | :--- | :--- | :--- |
| Primary button, dark grounds | `lamp` fill, `ink` text | `lamp-hover` | | `hill-4` fill, `cream-muted` text |
| Primary button, `hill-1` and `lamp` | `ink` fill, `cream` text | `dusk` fill | | Outlined in `ink`, no fill |
| Text link | Underlined, text color of its ground | Thicker underline | | |
| Voice choice | 2px `peach` border | `cream` border | `lamp` fill, `ink` text, filled radio | |
| Checkbox, 28px | 2px `peach` border | `cream` border | `lamp` fill, `ink` tick | |
| Text input, 16px text or larger | 2px `peach` border, `night` fill | `cream` border | | `hill-4` fill |
| Play button on a cover, 48px | `ink` circle, `lamp` mark | `lamp` circle, `ink` mark | Pause mark | Not shown |
| Play button on `lamp` or a strip, 48px or 56px | `ink` circle, mark in the ground color | `dusk` circle, `cream` mark | Pause mark | Not shown |
| Play button on `dusk` or `night`, 48px | `cream` circle, mark in the ground color | `lamp` circle, `ink` mark | Pause mark | Not shown |

- **Focus:** a 3px solid outline with a 3px offset: `cream` on dark grounds, `ink` on `hill-1`, `lamp` and the strips. Use `:focus-visible`. Never remove it without a replacement.
- **Disabled:** say next to the control what is still needed, such as "Tick both boxes to continue". Do not fade with opacity.
- **Loading:** keep the button's width and change its words ("Opening checkout…").
- **Errors:** `alert` text with an icon, beside the field or button that caused it, announced to screen readers. On a light ground, use `ink` text with the icon.
- A choice that contains play buttons is a radio control beside them, never a button wrapped around them.
- A play button on a cover is readable over any artwork because its mark sits on its own solid circle (12.00). Do not make the circle translucent.
- Play buttons say what they play: "Play a sample of The Golden Thread". Only one sound plays at a time, and nothing plays by itself.

## Motion

- Color changes on controls take 150ms, ease-out.
- A new wizard step may fade in over 200ms. Nothing slides, bounces or scales.
- Nothing moves on its own: no glow, drifting hills, fake waveform, parallax or scroll effects. A progress spinner is the exception.
- With `prefers-reduced-motion: reduce`, all of it is off except progress, which is also shown as text.

## Icons

Hugeicons (`@hugeicons/react`), stroke style, 20px or 24px, in the color of the text beside them. Do not add `lucide-react` imports; #184 removes the ones that remain. Use an icon only where it replaces or speeds up reading. Programs are identified by their covers, not by icons.

## Never

- Violet, blue, grey, pure black or pure white.
- Blurred glows, glass effects, gradient text, or gradients anywhere but the sky.
- A decorative waveform, or any picture of audio that plays nothing.
- A grid of matching rounded cards for things nobody chooses.
- Raw hex values or opacity-faded text in components. Use the tokens.
- Claims about results, studies, percentages, testimonials or countdowns.
- Hidden or faint safety and consent wording, or changes to that wording for looks.
- Stock photos of people meditating, spirals, pocket watches or swirling eyes.
