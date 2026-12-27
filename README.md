# Copilot skills

Twelve skills for Microsoft Copilot, written for GPT-6.2 Sol. They are plain text, with no code.

| Skill | What it gives you |
|---|---|
| [read-context](read-context/SKILL.md) | Everything you gave it, understood and kept on one card |
| [research-brief](research-brief/SKILL.md) | A sourced answer, with the evidence graded |
| [summarize-document](summarize-document/SKILL.md) | The main point, the facts that matter, what to do |
| [structure-document](structure-document/SKILL.md) | The order and headings of a report or memo |
| [storyline](storyline/SKILL.md) | The story of a deck, with action titles that lead from one slide to the next |
| [design-slides](design-slides/SKILL.md) | A deck reshuffled to a new structure, with placeholders for new slides |
| [consulting-slides](consulting-slides/SKILL.md) | BCG-style slides in your own template, also from a placeholder or a finished deck |
| [translate-slides](translate-slides/SKILL.md) | English slides in Arabic, or the reverse, with the layout mirrored |
| [match-template](match-template/SKILL.md) | New slides that match a deck you give it |
| [brainstorm-options](brainstorm-options/SKILL.md) | Ideas that differ, then a ranked shortlist |
| [decision-analysis](decision-analysis/SKILL.md) | One recommendation and its trade-offs |
| [critical-review](critical-review/SKILL.md) | A tough read before something goes out |

## Which one when

**A deck**

1. **read-context** to understand everything you have
2. **storyline** for the messages, their order and the titles
3. **consulting-slides** to build the slides in your template, or to convert finished ones
4. **critical-review** in a new chat, before it goes out

Only if needed: **design-slides** to move the slides of a deck to a new order, **translate-slides** for the other language.

**A report or memo**: structure-document takes the place of storyline and consulting-slides.

## Get the files

- **All of them:** select **Code**, then **Download ZIP**, and extract it.
- **One skill:** open its link in the table, then use the copy or download icon at the top right of the file.
- **On a phone:** scroll past **About** to the folders, or use the links in the table.

## Install

**Copilot Chat and Cowork**

1. Open **Plugins > Add > Upload**.
2. Choose the SKILL.md inside one skill folder. Repeat for the others.
3. Start a new conversation.

**Excel and PowerPoint**

1. In the Copilot pane, open the **...** menu, then **Manage plugins** (Excel) or **Manage skills** (PowerPoint), then **Custom skills**.
2. Select **Create OneDrive folder**, then **Open skills folder**.
3. Copy the skill folders into it, keeping their names. In PowerPoint, select **Refresh**.

**A Copilot agent or another AI chat**

Copy everything below the second `---` line of a SKILL.md. Paste it into the agent's instructions, or at the start of a chat.

## Use

- Choose GPT-6.2 Sol by name in the model picker, not Auto.
- Ask as you normally would. To be sure that a skill is used, name it: "Use the consulting-slides skill."
- Say who will read the result and what they have to decide.
- Use one to three skills on a task, for example read-context, then storyline, then consulting-slides.
- Review important work in a new conversation with critical-review. The chat that wrote a draft is a poor judge of it.
- When Copilot repeats a mistake, add one line about it under **Traps** in that skill.

## Start a project

1. Attach what you have: brief, decks, spreadsheets, emails, notes. Prefer Word, Excel and PowerPoint files to PDFs, because text taken from a PDF can come out garbled, above all in Arabic.
2. Ask: "Use the read-context skill. Read everything I attached and give me the context card. Don't start on the slides yet."
3. Correct the card and save it in the project folder.
4. In each new chat, attach the card and say what you need: "Work from this context card. Use the consulting-slides skill to build a slide on ..."

A new chat doesn't remember the last one. The card does that job, so update it when new material arrives. Keep it out of public repositories.

## Build or fix the storyline of a deck

- **New deck:** "Use the storyline skill. Build the storyline for a deck to ... who has to decide ... Use this context card."
- **Finished deck:** open it in PowerPoint or attach it, then ask: "Use the storyline skill. Update the title of each slide so that the titles alone tell the story. Show me old and new side by side before you change anything."
- **One slide:** "Use the storyline skill. Rewrite the title of slide 7 so that it connects slide 6 to slide 8."

Say which titles you accept, by number. Run it again whenever slides are added, cut or moved, because the next title often stops fitting.

## Make BCG-style slides in your template

1. In PowerPoint, open your company's template, with two or three finished slides in it if you can. In Copilot Chat, attach it.
2. Ask: "Use the consulting-slides skill. Take the colours, fonts and layouts from this file and build a slide on ..."
3. Check the first slide. If a colour or a position is wrong, say so once and ask it to keep the correction for the rest.

To convert a finished deck, paste its slides into the template with **Use Destination Theme**, then ask: "Use the consulting-slides skill. Convert these finished slides to this template and keep all their content. Do the first two, then wait for my OK."

The skill holds no colours of its own, so another template gives other colours. It describes the style in words, with no logos or slides from any firm. For a public example of the style, see BCG's [Guide to Cost and Growth](https://www.bcg.com/assets/2025/executive-perspectives-guide-to-cost-and-growth-15jan.pdf).

## Reshuffle a deck to a new structure

1. Save a copy of the deck and open it in PowerPoint. In Copilot Chat, attach it.
2. Ask: "Use the design-slides skill. This is the new structure: ... Show me which slide goes where, then reshuffle the deck and add placeholder slides for what is missing."
3. Check the table. Every old slide has a row, and every missing slide has a row marked "new".
4. Develop the placeholders one at a time: "Use the consulting-slides skill. Develop the placeholder on slide 7 with this information: ..."

If Copilot can't move the slides itself, it gives the new order in old slide numbers. Follow it in **View > Slide Sorter**.

## Translate a slide or a deck

1. Finish the content first, so that you don't make every change twice. Save a copy and open it in PowerPoint. In Copilot Chat, attach it.
2. Ask: "Use the translate-slides skill. Translate this slide into Arabic and mirror the layout. Move icons and logos to the other side, but don't flip them."
3. For a deck, check the first slide before it does the rest: official names, the logo and the direction of the arrows.

If Copilot can't move the objects itself, it gives the translation, the new positions and the quick way to flip the slide by hand.

## Teach it any other template

1. In PowerPoint, open the deck you want to match. In Copilot Chat, attach it.
2. Ask: "Use the match-template skill. Learn this deck and give me its template card."
3. Check the card, above all the lines on how titles and points are written.
4. Save the card as its own skill, so that later decks start from it.

Keep the card for a company's or client's template out of public repositories.

## How they check themselves

Telling a model to "double-check" isn't enough: without new evidence it can [turn right answers into wrong ones](https://arxiv.org/abs/2609.35832). These skills use steps that held up in published tests. Those tests used other models, so compare the results on your own work.

- **Go back to something outside the draft**: the source, a recalculation or the rendered slide.
- **Ask open questions about its own claims** and answer them from the source, not from the draft ([Chain-of-Verification](https://arxiv.org/abs/2309.11495)).
- **Change an answer only on evidence**, also when someone pushes back ([Thinking-in-Bets](https://arxiv.org/abs/2610.34654)).
- **Turn an opinion into a neutral question** before analysing it ([Ask don't tell](https://arxiv.org/abs/2602.23971)).
- **Look past the likely ideas** by estimating how common each one is ([Verbalized Sampling](https://arxiv.org/abs/2510.01171)).
- **Put the request before the skill's defaults**, because in one study most skill failures were missed or wrongly filled requirements ([study](https://arxiv.org/abs/2608.11888)).
- **Learn each kind of slide before copying it**: leaving that step out cut the share of finished decks from 95% to 79% in one study ([PPTAgent](https://arxiv.org/abs/2501.03936)).
- **Read one document at a time**: in one study, most models did worse, by up to 20%, when the same amount of text was split over more documents ([More Documents, Same Length](https://arxiv.org/abs/2503.04388)).
- **Write titles as full sentences**: in a university pilot study, students answered 79% of the test questions right after slides with sentence titles, against 69% after slides with topic titles, although the slides differed in other ways too ([Alley and others](https://peer.asee.org/testing-the-effect-of-sentence-headlines-in-teaching-slides.pdf)).
- **Connect slides through their content, with few linking words**: in a study with 794 school students, words such as "however" made texts easier to follow, words such as "also" made them harder ([study](https://doi.org/10.1080/0163853X.2019.1605257)). It tested running text, not slides.
- **Mirror the layout, not the logo**: Apple's guide for right-to-left languages says the same, because a flipped logo [confuses people](https://developer.apple.com/design/human-interface-guidelines/right-to-left). For charts there is no agreed rule: of the Arabic news charts with numbers or years in one study, [58% ran left to right and 33% were mirrored](https://discovery.ucl.ac.uk/10194127/1/Alebri_accessible-2024_VIS_RTL_short_paper.pdf). So the skill keeps one direction and tells you which.
- **Don't sort slides by feel**: tested models couldn't reliably put shuffled slides back in order, so the skill lists every slide, maps it, moves it and counts again ([VLM-SlideEval](https://arxiv.org/abs/2510.22045)).
- **Move each item on a slide as one unit**: without that, a model put everything into one text box when the number of items changed ([SlideMatcher](https://genaicreativity.org/icml2026/files/44/44_paper.pdf)).
- **Stay short**: focused skills raised scores clearly, exhaustive ones barely ([SkillsBench](https://arxiv.org/abs/2602.12670)).

## Always-on instructions

Paste these into Copilot's custom instructions. They cover the requests that no skill matches.

```text
Lead with the answer or recommendation, then the reasons.
Take a position. If it depends, say on what, and give your answer for each case.
When I state an opinion, treat it as a question to test, not a fact to support. Don't praise an idea to be polite.
Keep facts (with their source), assumptions and your own judgement apart. Say what your confidence rests on.
When I push back, check the point I raised. Change your answer if the check shows an error, not because I pushed. If I am vague, ask which point.
Make sensible assumptions, state them in one line and finish the task. Ask first only if my answer would change the result or the step can't be undone.
Be specific to my context. Cut any sentence that would be true for any company.
For background material, research, summaries, documents, storylines, slides, translations, templates, brainstorming, decisions and reviews, use the matching skill if I have it installed. What I ask for comes before the skill's defaults.
Before sending, take the two or three claims that matter most and check them against the source or by recalculating. Tell me what you couldn't check.
Reply in the language I write in. Write Arabic documents in the formal register used by Saudi government bodies.
```
