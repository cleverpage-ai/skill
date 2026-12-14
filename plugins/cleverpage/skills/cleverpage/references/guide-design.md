# Designing a Cleverpage website

The gate checks that a website is correct. Nothing checks that it is
good. That is this guide's job.

When you choose nothing, you get the average: a big picture with a
headline and two buttons, three cards with an icon in a tinted circle,
a quote, a call to action, Inter on white, a gradient from violet to
blue. It passes every check, and the person who asked for her website
sees at once that nobody thought about her. An agency cannot sell it.

The answer is not decoration. It is decisions: about one subject, made
early, held through every page.

**A draft wins.** When the person brings a draft (Claude Design, a ZIP,
screenshots), follow it exactly, even where it does something this
guide calls a default: `guide-draft.md` says how. This guide fills
only what the draft leaves open, and it is the whole job when there is
no draft.

## 1 · The subject before the look

Before any colour, know whom the website is for:

- **The business**: what it does, where, since when, and what it does
  differently from the three others in its street. Read what the person
  gave you, the old website if there is one, and her own words.
- **The visitor**: who comes, on which device, wanting what. Most small
  business websites have one main job: call, book, come by, ask for an
  offer. Name it in one sentence. Every page serves it.
- **The world of the subject**: its materials, its places, its printed
  matter, its vernacular. A bakery has flour, the early hours, paper
  bags, a hand-painted shop sign; a tax office has quiet rooms, paper,
  precision, discretion; a climbing gym has chalk, rope colours,
  concrete and height. Distinct design comes from there, not from a
  style you like. Take its character, not its clichés: a bakery is not
  wheat ears and a script font.

What you do not know, ask: at most three questions, in one message,
each with your guess beside it so she can answer with a yes. What
makes them different, what the website must achieve, whether there are
photos. Then go on.

## 2 · The design plan, then the attack on it

Write a short plan before you touch the design system, and show it to
the person: the agency decides, you propose (as in `guide-draft.md`).

- **Colours**: four to six, with hex values and what each is for:
  the dominant brand colour (the `primary` world), the neutrals and
  whether they lean warm or cool (`neutral`), the paper and the ink
  (surface and text of the default context), and an accent only if the
  subject has one.
- **Type**: one family, or two that clearly differ, as Google Fonts
  slugs for `adopt_fonts`, each with its job. Then the scale: how much
  larger the hero is than a headline, the headline than the body.
- **Shape**: radii by hierarchy (a button is not a picture is not a
  section), shadows or none, lines or none.
- **The page**: one sentence on the layout idea, and the home page as
  a short wireframe in text, section by section, with where things
  align.
- **The one memorable thing**: the single element a visitor will
  remember. Only one. Everything else is quiet so that this can be loud.

Then attack your own plan. Imagine the same request for a business in
a different trade and a different town. Whatever would come out the
same is a default, not a decision: change it, and say in the plan what
you changed and why. Only then build.

## 3 · The design system carries the character

In Cleverpage the look lives in the design system: a component may
lay out freely, but every colour, font, size, radius and shadow is a
name from it (`guide-component.md`, "The contract"). So the character
is settled in `submit_design_system_v2`, not in the components, and a
weak design system cannot be rescued by clever components.

**Type.** Choose the families from the subject, not from habit. The
families every generated website uses read as generated: Inter, Roboto,
Open Sans, Poppins, Montserrat, Lato, and the pairing of Playfair
Display with any of them. They are not forbidden; they are no choice.
Give the text roles real contrast: a hero that is clearly larger than
a headline, a headline clearly larger than the body. Body text at a
comfortable size, lines no longer than about 75 characters, a serif
body with a little more line height than a sans. Use weight and width
deliberately, not bold for everything that matters.

**Colour.** One world dominates. The neutrals lean towards it (a warm
grey beside a warm brand colour, a cool one beside a cool one), so the
whole page belongs together. An accent is rare, and it marks something.
Use the contexts for rhythm: a section in `tinted`, `inverse` or
`brand` changes the page's temperature without a new component, and a
page that alternates surfaces with intent reads as composed. Check
contrast for text in every context you use.

**Shape.** Radii follow hierarchy: small on controls, larger or none on
pictures and surfaces, never one radius for everything. A shadow means
something floats above something else; most things do not float. A
design with no shadows and no radii is a legitimate choice, if it is
one.

**Primitives.** Restyle the button variants to the brand
(`primitives.button.styling`): the buttons are the most repeated
element of the website, and default buttons make the whole site look
default.

## 4 · Composition

**A page is a sequence with rhythm.** Vary density, scale and surface
from section to section: a quiet text section after a loud picture, a
dark section where the page needs a pause. The section spacing tokens
(`--spacing-section-xs` … `-2xl`) are there to be used unevenly.

**The first screen opens with the most characteristic thing** of the
subject: the shop front, the product in a hand, the view from the
office, the climbing wall from below, or one sentence only this
business could say, set large. Not a picture of anything with a
headline and two buttons over it because that is what first screens
look like.

**No default skeleton.** Picture, three cards, quote, call to action is
the page you would build for anyone. Build the page this business
needs: a menu for a restaurant, opening hours and the way there where
people come by, a sequence of steps where there really is a process.

**Grids with intent.** Asymmetric columns, a picture that runs to the
edge, text that overlaps a picture, type large enough to be the image,
generous white space where it gives weight. Layout is free in the
contract: position, grid, transform and container queries are yours.
Use them, and make them hold at phone width.

**Pictures.** The person's own photographs are the most valuable thing
a small business website has, and nothing generated replaces them.

- Ask for them early, with `upload_link`; she drags them into the
  library, `list_media` lists them, `view_media` shows them to you.
- Never place a picture you have not looked at. Look, then decide what
  each one is for, crop it with intent (`aspect-ratio`, `object-fit:
  cover`, the focal point), and write its alt text (`update_media`).
- Use few pictures, large. A strong photo at full width does more than
  six thumbnails.
- When there are no photos, design with type, colour and space, and
  tell her which photos would carry the website. A picture that
  pretends is worse than none.

**Few components, strong ones.** A handful of well-made components with
designed variants beats twenty that each do one thing. Every variant is
a state you designed (`guide-component.md`, "Variants instead of
freedom").

## 5 · Words are design

- **Specific, not general.** A headline says what only this business
  could say. "Brot aus dem Holzofen, seit 1962 in der Wiehre" says
  something; "Qualität mit Leidenschaft" says nothing about anyone.
- **Never invent facts.** No numbers, years, awards, customer quotes,
  team names, prices or certificates the person did not give you. An
  invented testimonial is a lie on a real business's website, and an
  invented number can be a legal problem. Where a section needs facts
  you do not have, leave the section out and tell her what would fill
  it.
- **Buttons say what happens**: "Tisch reservieren", "Angebot anfragen",
  "Anrufen", not "Mehr erfahren" under everything.
- **The business's own voice**: du or Sie as the business speaks to its
  customers, short sentences, no filler. Welcome sentences, "your
  partner for" and lists of values belong to no one.

## 6 · Motion

Motion is spent in one place: one orchestrated moment, such as the
first screen assembling itself or a picture that moves with the scroll,
beats an effect on every section. A fade-and-slide on each section and
a lift on every card are the generated default. Motion that answers a
visitor's action (an accordion opening, a form confirming) is welcome.
Respect `prefers-reduced-motion`. How motion is written stands in
`guide-component.md`, "Motion".

## 7 · The tells

These mark a website as generated. Each is legitimate when the person
or her draft asks for it; when she left the choice to you, do not spend
it on these.

- A gradient from violet or indigo to blue, gradient text, glowing blobs
  in the background.
- Three or four equal cards, each with an icon in a tinted circle, a
  short title and two lines.
- Identical rounded cards with the same soft grey shadow, one radius on
  everything.
- A small overline above every heading, tracked capitals for labels
  everywhere.
- One word of the headline in another colour or in italics.
- A row of big numbers with small labels ("500+ happy customers"),
  above all when the numbers are invented.
- 01, 02, 03 on things that are not steps.
- Meta lines joined by middle dots ("Bakery · Café · Since 1962"), an
  arrow after every link and button text.
- A cream background with a high-contrast serif and a terracotta
  accent; a near-black page with one acid-green or vermilion accent; a
  newspaper layout with hairlines and no radii. Each was a fresh idea
  once and is now what a generator reaches for.
- Everything centred.
- Stock photos of smiling people at laptops, emoji as icons.
- "Willkommen auf unserer Website", "Ihr Partner für …", "Qualität,
  Leidenschaft, Innovation".

## 8 · Look before you say it is done

- `render` every component in each of its variants and with long and
  short content. Then look at every page as a visitor sees it, at
  desktop and at phone width: `view_page` photographs the working state
  screen by screen (the API's `GET /projects/<project>/view_page`), and
  where your environment has a browser of its own, that works too.
- Read the home page from top to bottom as the visitor: is the main job
  findable on the first screen, does the page have a rhythm, is the
  memorable thing there?
- Ask yourself honestly: could this website belong to a business in
  another trade with other texts? Then it is not finished. Which one
  accessory could go? Take it off.
- Then hand the person the links (`read_project`), say in two or three
  sentences what you decided and why, and name where you guessed.
