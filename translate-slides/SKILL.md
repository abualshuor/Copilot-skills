---
name: translate-slides
description: Translates finished slides between English and Arabic and mirrors the layout to match, so that an Arabic slide reads from right to left and an English one from left to right. Text, panels, tables, charts and arrows change direction. Icons, logos and photos move to the other side but are never flipped or mirrored. Use whenever a slide or deck has to exist in the other language, or when only its direction is wrong. Typical requests are "translate this slide", "make the Arabic version of this deck", "turn this into English", "flip the layout", "make it right to left", or in Arabic ترجم الشريحة, ترجم العرض إلى العربية, حوّل العرض إلى الإنجليزية, اعكس اتجاه الشريحة. To build a new slide in either language use consulting-slides.
---

# Translate slides

The finished slide should look as if it had been made in the other language: the words say the same thing, and the layout is the mirror image of the original.

**Everything changes sides. Only what points turns round. Icons, logos and photos are never mirrored.**

**The request comes first.** If the user wants only the words or only the layout, do that part. Translate speaker notes only on request. Work on a copy and keep the original to compare with. The steps below go from English to Arabic. Arabic to English is the same in reverse.

## 1. Look first

- **Every object**, also inside groups and on the layout behind the slide. The logo, page number, panel and lines often sit there.
- **Every picture.** Look at it, because its name doesn't help: a logo is often called "Picture 8", and an icon is often a small group of drawn shapes.
- **The terms.** List names, programmes, KPIs and words that repeat. Take the official Arabic names from the user's files or the body's own website, and use one term for one thing in the whole deck. Mark what you couldn't confirm.

For a deck, finish one typical slide, show it, then do the rest the same way.

## 2. Translate the message

Write in the formal register of Saudi government bodies. Say what the slide says, the way an Arabic author would put it.

- **Title**: the same claim, strength and figures. "Could" doesn't become "will".
- **Points**: a verbal noun where English has a verb («اعتماد الميزانية», «تعيين المقاول»). "We propose" becomes «يُقترح». Avoid headings that open with «عدم».
- **Counting**: the noun follows its number («4 ورش», but «12 ورشة»).
- **Bold**: the same ideas, not the same word positions.
- **Names**: the official Arabic name, with the abbreviation in brackets at first use. Officials keep their form of address («معالي الوزير»).
- **Units in words**: «96 مليون ريال», «الربع الأول من 2026», «على أساس سنوي».
- **Fixed labels**: Executive summary «الملخص التنفيذي», Key insights «أبرز الاستنتاجات», Next steps «الخطوات القادمة», Preliminary «أولي», Illustrative «توضيحي», Non-exhaustive «على سبيل المثال لا الحصر», Source «المصدر».
- **Nothing added, dropped or softened.** If the original is unclear or its figures disagree, translate it as it is and tell the user.

**Original:** "However, customers in the two regions wait three times as long for an appointment"

**Weak, word for word:** «ومع ذلك، العملاء في المنطقتين ينتظرون ثلاث مرات أطول لموعد»

**Strong:** «غير أن العملاء في المنطقتين ينتظرون ثلاثة أضعاف المدة للحصول على موعد»

## 3. Mirror the layout

**Start with the template (View > Slide Master).** If it has Arabic layouts, use them: they decide where the logo and page number go. If not, mirror a copy of the layout and apply it. Never cover the old logo with a white box and add a second one.

**Then move every object: new left = slide width - old left - width.** Top and size stay. On a slide 13.33 wide, an icon at 10.20 that is 0.50 wide goes to 2.63. Inside a group, measure from the edges of the group.

| Object | What happens |
|---|---|
| Icons, logos, photos, maps, flags, QR codes | Change sides, never mirrored |
| Icon drawn from several shapes | Moves as one closed block |
| Group of cards, rows or labels | Changes sides, and so does each part inside it |
| Arrows, chevrons, brackets, callouts, shapes with one cut or rounded side | Change sides and turn round (Flip Horizontal on that shape alone, its text stays readable) |
| Connectors | Join the same two objects, now from the opposite edges |
| Tables | First column on the right. Reverse the columns or set the table's direction, not both |
| Steps, timelines, trackers | Step 1 on the right, digits as they are |
| Bar and column charts | First category and axis on the right, horizontal bars growing to the left |
| SmartArt | SmartArt Design > Right to Left |
| Text | Left-aligned becomes right-aligned, centred stays centred |

- **An arrow that leads to the next step** turns round even if it was inserted as an icon. If you can't turn a shape, use its left-pointing twin.
- **Tilted shapes** tilt the other way: 30° becomes -30°.
- **Charts over time**: Arabic has no fixed rule. Follow the company's Arabic slides. If there are none, run the years from right to left like the rest of the slide. Keep one direction in the whole deck and tell the user which.
- **Labels above a chart** (growth boxes, trend arrows) stay with their bar. If you can't reverse the chart, move it and its labels as one block.
- **Photos and cover art**: if the title now lies on the busy part, shift or crop the picture.
- **Shadow or gradient strips** beside a panel are part of the panel and turn with it. In doubt, don't mirror.

## 4. Set the type

- **Direction**: right to left on every paragraph, not only right alignment. Otherwise full stops, brackets and bullets land on the wrong side.
- **Language setting**: Arabic for the whole text, digits and spaces included. Otherwise percent signs and spaces can land on the wrong side.
- **Digits**: 0-9, unless the template's Arabic slides use ٠-٩.
- **Signs and ranges**: "+9%" in an Arabic line turns into "9%+". Write «بزيادة 9%» and «من 10 إلى 15». Set a signed figure that stands alone to left to right.
- **Font**: the template's Arabic font, or Sakkal Majalla about 15% larger if it has none. No italics.
- **Fit**: cut words, not the type size, and tell the user what you shortened.
- **Charts**: translate the labels in the chart's data sheet, or the English comes back at the next edit.

## 5. If you can't change the file

The same goes for a part that you can't change, such as the layout. Give the user:

1. A table: object, original, translation.
2. A list: object, new left position, turns or not.
3. The quick way by hand: draw a temporary rectangle the size of the slide, so that the flip turns around the middle of the slide. Group it with everything except the title and tables, choose **Shape Format > Rotate > Flip Horizontal**, ungroup and delete the rectangle. Then flip each icon, logo and picture once more: it stays on its new side and reads normally again. Set the text with **Home > Right-to-Left**, a button that appears once Arabic is an editing language in Office.

## 6. Check

Look at both slides side by side, fix what fails and look again.

- Is the new slide the mirror image of the old one, while every word, digit, icon, logo and photo still reads normally? Is there only one logo?
- Do the arrows point to the next step? Is step 1 on the right?
- Are all objects there, with the same figures, units and signs? For a few of them, do old left, new left and width add up to the slide width?
- Read only the new title and say in the other language what it claims. Is it the same claim?
- Is any English left, any text cut off, any word alone on the last line?

Then tell the user in a few lines: terms you couldn't confirm, labels you shortened, the direction of charts over time, and what you couldn't change, such as text inside pictures or think-cell charts.

## Traps

- Text that is right-aligned but still runs left to right.
- An icon in pieces, because its parts were mirrored one by one.
- Flipping everything and leaving it there, with the logo and the icons mirrored too.
- Arabic that follows the English sentence word by word.
