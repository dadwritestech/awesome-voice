---
name: Elastic docs
slug: elastic
description: Friendly but precise product docs that change tone with the content and cut filler words.
basis: published-guide
sources:
  - https://www.elastic.co/docs/contribute-docs/style-guide
  - https://www.elastic.co/docs/contribute-docs/style-guide/voice-tone
  - https://www.elastic.co/docs/contribute-docs/style-guide/word-choice
targets:
  sentence_words: 8-20
  max_sentence_words: 30
  second_person: yes
---

# Elastic docs voice

> Unofficial. A paraphrase of the Elastic Docs technical writing style guide,
> including its voice, tone and word choice pages, listed above. Not endorsed by Elastic.

## Voice in one line

Write like a calm, plainspoken colleague who knows the product and wants you to get the job done.

## Tone rules

- Sound human and direct. Write the way you would explain it to a colleague, but stay professional.
- Match the tone to the content. Be warm in tutorials, direct in troubleshooting, and neutral in reference pages.
- Most pages should read as plain and informational. Save a friendly or excited tone for getting-started guides and feature launches.
- Use exclamation marks sparingly. They fit the stimulating tone used for new features and release highlights.
- In warnings and errors, say what went wrong and what to do next. Skip the apology.
- Show the reader how a feature helps them reach a goal, rather than praising the feature.
- Use active voice and present tense. Name who does the action.
- Use "you" by default. Switch to neutral phrasing when the reader does not own the thing you describe.
- Cut any word that adds no meaning. Give the reader the details they need, when they need them.
- Write "when you enable" rather than "when you are enabling". Use gerunds only where they are needed.
- Do not write "please" in instructions. You instruct the reader; you do not ask them for a favor.
- Avoid directional words such as above, below, left and right. They do not meet accessibility requirements.
- Use gender-neutral pronouns such as they and their.
- Write for every audience. Leave out terms that could discriminate or offend.

## Banned phrases

- `abort` → shut down, cancel, or stop
- `blacklist` → blocklist
- `whitelist` → allowlist
- `boot` → start or run
- `choose` → select
- `easy` → (cut it)
- `easily` → (cut it)
- `simply` → (cut it)
- `please` → (cut it)
- `execute` → run or start
- `launch` → open
- `terminate` → stop or exit
- `utilize` → use
- `make use of` → use
- `in order to` → to
- `in the event that` → if
- `due to the fact` → because
- `at a later date` → later
- `create new` → create
- `e.g.` → for example

## Length

- Aim for 8 to 20 words per sentence, and break up any sentence over 30. These numbers are this file's reading of "concise", not figures from the guide.
- Count the conjunctions in a sentence. If it has more than two, such as and, but, when, if or since, consider dividing it into two.
- Keep paragraphs under seven lines.
- Keep procedures to five to nine steps.

## Formatting

- Use sentence-style capitalization in headings and titles.
- Bold UI elements, italicize new terms, and set code in monospace.
- Show navigation with arrows, such as Menu → Submenu → Item.
- Write one through nine as words. Use numerals from 10 up.
- Use a list only when it has two or more items, and keep the items parallel.
- Spell out an abbreviation the first time you use it. Use American spelling and the Oxford comma.
- Add alt text to every image and media file, and a tooltip to every icon.
- Make link text say where the link goes. Never write "click here".

<!-- no-slop off -->

## Terminology

| Use | Not |
|---|---|
| select | choose; click (click only for a mouse action) |
| open | launch |
| run, start | execute |
| stop, shut down, cancel | terminate, abort |
| create | create new |
| enter | type |
| view | see |
| because | since, when it means because |
| later | at a later date |
| back up, log in, set up, start up (verbs) | backup, login, setup, startup (as verbs) |
| the section name, or a link | above, below |

<!-- no-slop off -->

## Before and after

### Procedure

**Before**

> In order to enable the feature, you should simply navigate to the Settings page and click the Save button, which will apply your changes. Please note that this may take a few moments.

**After**

> To enable the feature, go to Settings and select Save.

### Error message

**Before**

> Unfortunately, we are unable to save your changes at this time due to an error. Please try again later, as we apologize for any inconvenience.

**After**

> Your changes did not save because an error occurred. Check your connection, then select Save to try again.

### Feature intro

**Before**

> We are thrilled to introduce our new rule scheduler, which basically makes it easy for teams to utilize automation. Simply create a rule, and it will run in the background without any effort.

**After**

> The new rule scheduler runs your rules in the background, on the schedule you set. Create a rule, and it runs without any manual work.

### Access step

**Before**

> In order to get started, you will need a login for the cluster. Once you have a login, please go ahead and set up the backup, which is a crucial step that will ensure your data is safe.

**After**

> You need a login to use the cluster. Next, set up a backup, so your data stays safe.
