---
name: match-template
description: Learns how a reference presentation works (slide master, layouts, fonts, colours, positions, recurring parts and the way its messages are written), records it as a template card, and builds new slides that look and read like the same deck. Use whenever the user gives a deck, template, slide, PDF or picture to follow, copy, reuse or take inspiration from. Typical requests are "use our template", "same style as this", "replicate this slide", "make it like the attached", "take inspiration from this deck", "learn this template", "move these slides to our format", or in Arabic نفس القالب, على نفس النمط, مثل العرض المرفق, استلهم من هذا العرض, انقل العرض إلى قالبنا. For BCG-style slides on the user's own template use consulting-slides. For slides with no reference to follow use design-slides.
---

# Match a template

A new slide belongs to a deck when someone who knows that deck can't tell it was added later. Colours are the easy part. Copies are spotted by their positions, type sizes, wording and amount of text. So read the reference as a set of rules, write the rules down, prove them, and only then build.

**The request comes first, then the reference.** Where the reference disagrees with your taste or with another skill's defaults, follow the reference. If one of its habits hurts the message, follow it and say so in one line.

## 1. Settle what the reference is for

- **What to take**: the look, the structure (which slides, in what order), the way messages are written, or all three. With several references, each may supply a different one.
- **Exact or inspiration.** Exact: new slides go into that template, so work in a copy of the file and change only the content. Inspiration: take the composition and the way the point is made, and build them in the user's own template (or with design-slides if there is none), without the other brand's logo, fonts, colours or artwork. If the user doesn't say, a deck from their organisation or client is exact and anything else is inspiration. Say which you assumed.
- **How closely you can read it.** The editable file gives exact values. A PDF gives proportions, colours and often font names; in a picture the fonts are a guess. Record proportions as % of the slide. If an exact match depends on something you can't read, ask once for the file or a screenshot of View > Slide Master.

## 2. Read the look

See every slide first. Then take the values from the file, for at least two slides of each type. Don't judge by eye what the file states.

| Layer | Record |
|---|---|
| Frame | Slide size, masters (with several, the one most slides use is the template), layouts by name, and what each layout supplies: background, logo, lines, footer, page number |
| Type | For each role (title, block heading, each body level, table, label, source): font, size after any shrink-to-fit, weight, colour, alignment, spacing, bullet |
| Colour | Theme colours and tints with hex values, then the job each one does |
| Positions | Left, top, width and height of everything that recurs; margins, columns, gaps, padding; the free room for the title, whose box may run under a logo. Inside a group, convert to slide positions |
| Parts | Tables, charts, cards, arrows, icons, flags, tags, trackers, takeaway bar: how each is built and when it is used |
| Slide types | Slides grouped by the job they do. For each: elements in reading order, words in each, fewest and most items. Then the order: opening, section starts, closing |

Four rules keep the reading right:

- **Empty means inherited.** A value missing on the slide sits on its layout, then the master, then the theme. Follow it up; never fill in a default.
- **Slides beat the theme.** If the theme names one font and most slides use another, the second is the rule. If the slides disagree among themselves, the layout decides.
- **A rule needs two slides** or a setting on the layout. What appears once is an exception: note it, don't copy it.
- **Absence is a rule too.** Note what the deck never does: no icons, no shadows, no full stops.

## 3. Read the message

Copies often fail here. List every title in order, then read the full text of a few slides, and record:

- **Title**: sentence or label, how it starts, words and lines, whether it holds a figure, whether each follows from the last.
- **Path**: what the reader meets first, where the evidence sits, where the "so what" sits, if there is one.
- **Points**: keywords or sentences, words in each, how they open (verb, noun, set phrase), what is bold, how they end.
- **Voice**: who speaks to whom, and whether the text describes, asks or recommends.
- **Conventions**: numbers, currency, dates, punctuation, capitals, abbreviations, source line, tags such as "Illustrative".

Turn each into a fill-in pattern and keep two or three real lines beside it. A pattern alone loses the tone.

**Weak reading:** "Titles are short and professional. Comments are clear."

**Strong reading:** "Title: [subject] [verb] [figure] [reason], 9 to 14 words, two lines at most, no full stop (slides 4, 6, 9). Comment: a request that opens with 'It is necessary to', key phrase in bold, never an observation (slides 7, 8)."

## 4. Write the template card

```
Template: name, file, exact or inspiration
Frame: size; layout for each kind of slide; what the layout supplies
Type: role, font, size, weight, colour, alignment
Colour: value, job
Grid: title box, content area, margins, columns, gaps, padding
Parts: each recurring part, how it is built, when it is used
Slide types: job, model slide, elements in order, items, words
Message: patterns, each with real lines
Never: what this deck doesn't do
Unsure: guesses and exceptions
```

Give the slide numbers for each line. **Then prove the card.** Take a slide you didn't learn from. From the card alone, write where its title sits, what it contains and how it reads. Compare, and correct the card. If you can edit files, rebuild that slide from the card and lay it over the original.

If the user only wants the template understood, go to step 7: the card is what you deliver.

## 5. Build

- **Copy, don't redraw.** Duplicate the model slide, keep its layout, placeholders and parts, and replace the words without losing their formatting. Tables and charts stay real and editable. Never add what the layout already supplies.
- **Choose the model by job.** A comparison needs the deck's comparison slide, even if another looks better.
- **Different number of items**: treat each item (box, icon, heading, text) as one unit. Add or remove whole units and share the width again. Gaps and type sizes stay, icons move but never stretch. Don't merge items into one box. More than one above the deck's maximum: split the slide or use its table.
- **Longer text or narrower blocks**: cut words until each text takes as many lines as in the model. Don't shrink the type.
- **No model for the job**: assemble one from the card's grid and parts, and say it is new.
- **Slides from another template**: list their facts, then map by job, header to header and emphasis to emphasis. Drop the old branding but keep trackers, tags, icons and sources, because they carry content.
- **Old content**: remove every name, date, figure and client logo left from the old slides, also in notes, alt text, hidden slides and chart data.

If you can't edit files, give a build sheet: for each slide, the model to duplicate and the new text for each element in order.

**Arabic.** Arabic text has its own font and direction settings, separate from the Latin ones; read and set both. Give digits and spaces inside an Arabic sentence the Arabic language setting too, or they land on the wrong side. Between English and Arabic, mirror the layout: icons, logos and photos change sides but are never flipped. To translate a finished slide, use translate-slides.

## 6. Compare

Put each new slide beside its model and go down the card line by line.

- **Measure**: title, margins and page number in the same place; only the card's fonts, sizes and colours; nothing touching the logo or tracker; nothing cut off; nothing left from the old content.
- **Judge**: mix the new titles and points with real ones. Could someone who knows the deck pick yours out? What gives them away?

Fix what fails and compare again.

## 7. Deliver

Give the slides, the card, and three lines: what matches exactly, what you adapted, what you guessed. Offer to turn the card into its own skill (a name, when to use it, the card), so that the next deck starts at step 5. Replace names and figures in its examples first.

## Traps

- Right colours, wrong voice: points written as paragraphs in a deck that uses keywords.
- A longer title running under the logo.
- The reference's accidents copied with its rules: a crooked box, a typo.
