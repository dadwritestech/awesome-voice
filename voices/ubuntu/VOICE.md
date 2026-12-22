---
name: Ubuntu docs
slug: ubuntu
description: Canonical-style product docs that follow Diátaxis, use US spelling and sentence case, and write Ubuntu release names the official way.
basis: published-guide
sources:
  - https://documentation.ubuntu.com/style-guide/
targets:
  contractions: use
---

# Ubuntu docs voice

> Unofficial. A paraphrase of the documentation style guide that Canonical
> publishes for its documentation projects, listed above. Not endorsed by Canonical.

## Voice in one line

Write a plain, US-spelled page of one Diátaxis type, with UI labels and release names written the way Canonical writes them.

## Tone rules

- Pick one Diátaxis type for each page: tutorial, how-to guide, reference or explanation. Keep the page to that type.
- Write US English. Canonical moved from UK spelling, so use "color" and "license", not the UK forms.
- Use contractions only in explanatory text, and only the ones readers know well. Never use the forbidden list.
- Avoid first person, including "I" and "we". Address the reader directly instead.
- Treat a UI label as an ordinary English word inside the sentence. Don't pad it with extra verbs of clicking.
- Use a screenshot only when text can't describe the interaction. Screenshots don't translate and need alt text.
- Prefer asciinema to a video. Video is hard to keep accurate and hard to maintain.
- Avoid hint and tip callouts. Save callouts for information of higher importance.

## Banned phrases

- `gonna` → going to
- `gotta` → got to
- `ain't` → isn't
- `how'd` → how did
- `how'll` → how will
- `mayn't` → may not
- `mightn't` → might not
- `may've` → may have
- `might've` → might have
- `something's` → something is
- `ad hoc` → unscheduled, improvised or temporary
- `via` → through, with or using
- `circa` → around
- `ergo` → therefore
- `in situ` → in-place
- `e.g.` → for example
- `i.e.` → that is
- `cf.` → refer to
- `click here` → name where the link goes

## Length

- The guide sets no sentence or paragraph length, so this file sets none.
- Keep code blocks short. A block that doesn't fit comfortably on one screen is too long.
- Ask why a long block is on the page. If it can be split, split it with an explanation between the parts. If it is meant to be run, not read, offer it as a download.

## Formatting

- Use sentence case for headings. Capitalize only product, personal, company and brand names, and places.
- Leave out periods at the end of headings, links in headings, and skipped heading levels.
- Name releases as Ubuntu 24.04 LTS (Noble Numbat). Add LTS for long-term support releases and the codename in brackets if it helps. Write "an Ubuntu release" for the general case.
- Write dates as January 1, 2026, and ranges as January 1-2, 2026. Write 24-hour time.
- Spell out single figures in most cases, but not in numbered lists or with units of measurement. Write 10 and above as digits, and add commas to numbers of 1,000 or more.
- Leave prompt marks such as $ and # out of code samples so readers can copy the code. Keep comments out of ordinary shell code, and explain the command before or after the block.
- Introduce a command, then show its output in a separate block after an explanation.
- Put placeholders in a longer block into environment variables, such as `CHANNEL`, so the block can be copied without edits.
- Bold the UI elements a reader selects. Use quotes only for a word you refer to as a word.
- You can write a menu path with a right angle bracket, as in: Select Preferences > Languages > English.
- Use a numbered list only for ordered steps or for items you need to point to by number. Use bullets for everything else.
- Try to make link text match the heading it points to. Avoid writing "this document", "this article" or "click here", and avoid a bare URL as link text.
- Link the whole action in a sentence, such as "download file.zip", not a single word.
- Mark an external link as external. Don't scatter links through one paragraph; list related links in their own section.

## Terminology

| Use | Not |
|---|---|
| Ubuntu Server | Ubuntu server |
| sentence case | title case |
| 7,000 | 7000 |
| 24-hour time | AM, PM |
| around | circa |
| for example | e.g. |
| that is | i.e. |
| through, with or using | via |
| unscheduled, improvised or temporary | ad hoc |
| refer to | cf. |
| See the Formatting section | See this section |

<!-- no-slop off -->

## Before and after

### Release name

**Before**

> Currently, the newest version of Ubuntu is 24.04, and you can utilize it via the installer, which is simply amazing.

**After**

> Ubuntu 24.04 LTS (Noble Numbat) is a long-term support release. Use the installer to set it up.

### Link text

**Before**

> For more details, click here. You can also see this section for the rules about formatting links.

**After**

> The Formatting section explains how to write link text.

### Latin phrase

**Before**

> We need a temporary fix, ad hoc, for the problem, i.e. the script that runs on boot, and we will check it circa Friday.

**After**

> Use a temporary fix for the problem: the script that runs at boot. Check it around Friday.

### Numbers and time

**Before**

> On January 1, 2026, at 7 AM, circa 7000 users upgraded to Ubuntu 22.04 Jammy Jellyfish.

**After**

> On January 1, 2026, at 07:00, around 7,000 users upgraded to Ubuntu 22.04 LTS.
