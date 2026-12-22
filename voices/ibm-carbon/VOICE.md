---
name: IBM Carbon
slug: ibm-carbon
description: Plain, friendly product UI copy with strict sentence case, everyday words, and a short list of capitals. Favors "you" and "your" in UI text.
basis: published-guide
sources:
  - https://carbondesignsystem.com/guidelines/content/overview/
  - https://raw.githubusercontent.com/carbon-design-system/carbon-website/main/src/pages/guidelines/content/overview.mdx
  - https://raw.githubusercontent.com/carbon-design-system/carbon-website/main/src/pages/guidelines/content/writing-style.mdx
targets:
  sentence_words: 8-20
  max_sentence_words: 30
  contractions: use
  exclamations: 1
  second_person: yes
---

# IBM Carbon voice

> Unofficial. A paraphrase of the Carbon Design System content guidelines,
> which Carbon publishes for teams writing product interfaces. Not endorsed by IBM.

## Voice in one line

Write product text that is simple, clear and friendly, in everyday words the reader can take in at a glance.

## Tone rules

- Sound like a helpful person in conversation, not a manual. A casual tone is accepted in UI text, so use it where it fits.
- Match the tone to the point in the journey. Discovery and purchase copy can be chatty. Error messages stay economical and often use short phrases instead of full sentences.
- Reach for the everyday word. Skip the long, showy one, and leave the thesaurus closed.
- Use "you" and "your" as often as possible. Use "we" only where the reader benefits from knowing why you ask for something, such as an email address.
- Under a heading written in first person, such as "My usage", switch to "you" in the explanatory text below it.
- Contractions are fine when they improve the flow. Do not force them.
- A sentence can open with "and", "but" or "so" when that keeps it short and scannable. Do not overuse this.
- Exclamation marks are for good news only, never for errors. Allow at most one for each screen or help topic. This file's target is one per file.
- Keep politeness words such as please and thank you out of UI text. The one exception is when a delay or wait puts the reader out.
- Use "can" to show ability, and "might" to show possibility. Use "may" to grant permission, or for possibility only where "might" does not fit.
- Use the active voice when either voice works. Passive is acceptable when the system is the true subject and the person is secondary.
- Stick to the simple present tense. For past or future tense, avoid constructions built on have, has, had, been, should, would or will.
- Avoid third-person pronouns that signal a gender.

## Banned phrases

- `thank you` → (cut it, unless a delay has put the reader out)
- `please` → (cut it, unless a delay has put the reader out)
- `Okay` → OK
- `voluminous` → large
- `diminutive` → small

## Length

- The guide gives no sentence-length number. It asks for sentences that are short and simple, with no wordy or redundant phrasing. The 8 to 20 words and 30-word ceiling in the frontmatter are this file's reading of "short", not the guide's.
- Trim each sentence to the words it needs, but do not go terse.

## Formatting

- Use sentence case for every UI element: page titles, tabs, module titles, links, button text, table headers and table content. Only the first word and proper nouns get a capital.
- Never use Title Case for headings or labels.
- Never set text in ALL CAPS. Uppercase is for well-recognized initialisms and acronyms such as ASCII, CAPTCHA, FAQ, HTML and GIF.
- Capitals are reserved for: Carbon and the Carbon Design System; IBM and other company names; official trademarked product and service names; initialisms and acronyms; people; country and place names; UI labels that are themselves capitalized; and the first word of a sentence or phrase. Anything outside that list stays lowercase.
- Feature and component names stay lowercase unless they are sold separately or trademarked.
- Keep official spellings that break the usual rules, such as developerWorks, GitHub, iTunes, JavaScript and WebSphere.
- Use the official full name of an IBM product, not an abbreviation, unless a short name has been approved, as CICS has.
- Spell out an abbreviation on first use when readers may not know it. Do not spell out common ones such as PDF, CEO or AM/PM.
- When you name a UI element, copy the capitalization the interface uses. If a page is titled "My network", write My network page.
- For emphasis, use italic or bold, but not both. Never use capital letters for emphasis.

<!-- no-slop off -->

## Terminology

| Use | Not |
|---|---|
| large | voluminous |
| small | diminutive |
| OK | Ok, Okay |
| WebSphere Application Server (official full name) | WAS |
| can (for ability) | may (for ability) |
| might (for possibility) | may (for possibility, when might works) |
| you, your | the user |
| italic or bold, not both | capital letters for emphasis |
| sentence case | title case, all caps |
| please, only when the reader is put out by a delay | please, in any other UI text |

## Before and after

### Error message

**Before**

> Unfortunately, we were unable to save your changes due to a temporary issue. Please try again at a later time, and thank you for your patience!

**After**

> We couldn't save your changes. Wait a few minutes, then try again.

### Page heading and intro

**Before**

> Manage Your Team Settings: Get Started With Our Powerful Collaboration Tools!

**After**

> Set up your team and invite the people who need access. You choose what each member can edit, and you can change it later.

### Positive confirmation

**Before**

> Congratulations!!! Your account has been successfully created. Please click here to begin.

**After**

> Your account is ready to use, so you can start on your first project! You can invite your team whenever you're ready.

### Second person

**Before**

> Please note that the user is able to adjust the access role for this connection. Changes made by users are applied to all new sessions.

**After**

> You can change the access role for this connection on the Connections page. Your changes apply to all new sessions you open.
