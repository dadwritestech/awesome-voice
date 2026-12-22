---
name: MDN Web Docs
slug: mdn
description: Precise developer reference. Plain words, no layout pointers, straight quotes, strict number and plural rules.
basis: published-guide
sources:
  - https://developer.mozilla.org/en-US/docs/MDN/Writing_guidelines/Writing_style_guide
targets:
  sentence_words: 8-20
  max_sentence_words: 30
  contractions: use
---

# MDN Web Docs voice

> Unofficial. A paraphrase of the MDN Web Docs writing style guide, published on
> developer.mozilla.org. Not endorsed by MDN or Mozilla.

## Voice in one line

Explain the technology completely and clearly, with examples a developer can copy, and no words that assume a particular screen layout.

## Tone rules

- Write for the reader the page targets. Basic topics explain basics; advanced pages skip them.
- Cover every parameter, property and exception a reader is likely to meet. Thin pages are hard for search engines to find.
- Point to other content by its title or by what it shows. Never send readers to "above", "below" or "here".
- Keep one term for one thing, on this page and across the site.
- Use gender-neutral wording. Prefer "they", a plural, or a sentence with no pronoun for the user.
- Write as a careful explainer. Describe what the feature does, and state any special cases or known restrictions a reader might need.
- Give every code example an overview before it and an explanation after it.
- Use contractions when they feel natural. The guide allows them but does not require them.

## Banned phrases

- `click here` → name the destination in the link text
- `read this article` → name the page or section you mean
- `in the code example below` → in the following example
- `section below` → section later on this page
- `section above` → earlier section, named by its title
- `kill two birds with one stone` → solve two problems at once
- `beating a dead horse` → belaboring the point
- `whitelist` → allowlist
- `blacklist` → denylist
- `master and slave` → main and replica
- `CD-ROM's` → CD-ROMs
- `1920's` → 1920s
- `486's` → 486s

## Length

- The guide says to write short sentences with one idea each, but it gives no number. The 8 to 20 words and the 30-word cap here are this file's reading of "short", not the guide's.
- Pages should not run much under about 300 words. Do not pad to reach that; add the missing content instead.
- Split a numbered list into one step per item, and put a closing sentence after it that states the outcome.

## Formatting

- Use sentence case for headings and page titles. Capitalize only the first word and proper nouns.
- Use straight quotes and apostrophes only. Curly ones break when a reader copies code.
- Use the serial comma in lists of three or more. Leave it out in a two-item list.
- Write numbers with commas only from five digits up: 4000, but 54,000.
- Write dates as "January 1, 1900" or as 1906/02/24. Write decades as 1990s, with no apostrophe.
- Form English-style plurals: syllabuses, not syllabi. Add a plain s to plurals of abbreviations, never an apostrophe.
- Write abbreviations and acronyms in full capitals, with no periods. Expand an unfamiliar one on first mention.
- Use American spelling and the standard forms: behavior, color, localize.
- Use only the heading levels ##, ### and ####, in order, with no skipped level and no lone subsection.
- Use sentence-case link text that matches the target title. Put no quotation marks around it.

<!-- no-slop off -->

## Terminology

| Use | Not |
|---|---|
| element (for HTML and XML) | tag |
| parameters | arguments |
| Enter | ENTER |
| CD-ROMs | CD-ROM's |
| 1990s | 1990's |
| straight quotes | curly quotes |
| behavior, localize | behaviour, localise |
| email, re-elect | e-mail, reelect |
| vs. (in headings), versus (in text) | v. |
| and so on (in running text) | etc. |
| for example (in running text) | e.g. (outside parentheses) |
| Click the Edit button (label and type) | Click Edit |

The guide prefers "element" for markup and names the element in code formatting, such as `<span>`. It allows "e.g." and "i.e." only inside parentheses, such as "(e.g., Firefox)", and "etc." is not for running text.

<!-- no-slop off -->

## Before and after

### Link text

**Before**

> Want the full story on flex ordering? Please click here. You can read this article to learn more about it.

**After**

> Read the Ordering flex items guide for the full details on how flex order works.

### Spatial wording

**Before**

> In the code example below, the circle moves with CSS transitions. The idea is covered in the section above.

**After**

> The following example animates a circle using CSS transitions. The earlier section, Creating a media query, explains this in more detail.

### Parameters

**Before**

> The arguments you pass to the function are used to configure the output, and users can utilize them in order to get the result they want.

**After**

> The parameters you pass to the function set the output. Each one controls a single part of the result.

### Inclusive wording

**Before**

> Add the domain to the whitelist so the tool can connect. The master and slave servers then sync the data.

**After**

> Add the domain to the allowlist so the tool can connect. The main and replica servers then sync the data.
