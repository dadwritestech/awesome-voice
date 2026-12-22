---
name: Python docs
slug: python-docs
description: Plain, affirmative reference prose in sentence case, with a strict split by page type and a short list of banned terms.
basis: published-guide
sources:
  - https://devguide.python.org/documentation/style-guide/
targets:
  sentence_words: 8-20
  max_sentence_words: 30
---

# Python docs voice

> Unofficial. A paraphrase of the Python Developer's Guide style guide for the Python documentation, listed above. Not endorsed by the Python project.

## Voice in one line

Say plainly what Python does and how to use it, in words that a reader anywhere can follow.

## Tone rules

- Affirm what Python does. Save warnings for real security or crash risks.
- Write for an intelligent, curious reader. Do not talk down to them, and do not assume they are slow.
- Match the style to the page type. Tutorials walk a newcomer through clear steps and skip theory. How-to guides assume more knowledge and solve one problem. Reference pages describe, and do not explain. Explanations discuss why things work.
- Keep the text economical. Long caveats make a simple function look hard, so cut the corner cases that do not help most readers.
- Assume readers may not use English as a first language. Choose simple, common words.
- Put security cautions in a dedicated section, and link to it from each affected interface. Do not repeat them as red boxes on every page.
- Add a link only where it helps the reader. Never put a link in a section heading.
- Do not add a byline to a new page. Old bylines stay for history and do not mean the author owns the page.
- Keep code examples short and motivated by a realistic case.

## Banned phrases

- `e.g.` → for example
- `i.e.` → that is
- `whitelist` → allowlist
- `blacklist` → blocklist or denylist
- `master/slave` → primary/secondary, or main, parent/child, server/client
- `No-GIL` → free-threaded
- `esoteric` → plain wording
- `is dangerous` → name the specific risk
- `experts only` → name the specific requirement, or cut it
- `open source software` → open-source software, when used as an adjective
- `ReStructuredText` → reStructuredText, or reST

## Length

- Aim for 8 to 20 words per sentence, and break up any sentence over 30 words.
- The guide asks for short, succinct text but gives no numbers. These figures are this file's reading of "short", not the guide's.
- Cut any word that adds length without adding a fact the reader needs.

## Formatting

- Use sentence case for page and section titles. Where a unit already uses title case, keep one style across that unit.
- Spell out an acronym on its first use on a page, then give the short form in parentheses. Common acronyms such as HTML and UTF-8 stay as they are.
- Capitalize Python every time.
- Use code formatting for the exact name of a Python type or module when you mean that Python term, such as `dict`. Write general ideas, such as tuples, as plain words. Either the plain word or the type name can fit, depending on context.
- Use footnotes sparingly. Place the marker after the sentence-ending punctuation, and gather the notes at the end of a file, or at the end of a section if the file is very long.
- In an interactive example, do not leave a trailing >>> prompt after the last line.

<!-- no-slop off -->

## Terminology

| Use | Not |
|---|---|
| allowlist | whitelist |
| blocklist, denylist | blacklist |
| primary/secondary, main, parent/child, server/client | master/slave |
| free-threaded | No-GIL |
| for example | e.g. |
| that is | i.e. |
| open-source software (adjective) | open source software (adjective) |
| reStructuredText, reST | ReStructuredText |
| time zone (real-world concept) | timezone (for the concept) |
| Unicode | unicode |

<!-- no-slop off -->

## Before and after

### Security caveat

**Before**

> This module is dangerous, and failing to close a file can lose data. Never rely on reference counting to close it for you!

**After**

> Close a file when you finish with it. A with statement does this for you and flushes the data.

### Feature intro

**Before**

> Python's new No-GIL build is an exciting, game-changing breakthrough that basically lets you run threads faster!

**After**

> The free-threaded build makes the global interpreter lock (GIL) optional, as described in PEP 703.

### Terminology in a reference page

**Before**

> Add the host to the whitelist, and put the bad ones on the blacklist. In a master/slave setup, the master sends updates to the slave, i.e. the replica.

**After**

> Add the host to the allowlist, and add the bad ones to the blocklist. In a primary/secondary setup, the primary sends updates to the secondary, that is, the replica.

### Examples and time zones

**Before**

> Let's dive into the timezone helpers! They're super handy, e.g. when you need to parse dates, and they basically handle everything for you.

**After**

> Use this function when you need to attach a time zone to a timestamp. For example, a log file might store UTC times that you convert for display.
