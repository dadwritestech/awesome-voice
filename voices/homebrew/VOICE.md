---
name: Homebrew
slug: homebrew
description: Plain British English for an open-source audience. Judgement over rules, no Oxford commas, no em dashes, and repository never repo.
basis: published-guide
sources:
  - https://docs.brew.sh/Prose-Style-Guidelines
targets:
  sentence_words: 8-20
  max_sentence_words: 30
---

# Homebrew voice

> Unofficial. A paraphrase of the Homebrew prose style guidelines listed above.
> Not endorsed by Homebrew.

## Voice in one line

Write plain, correct British English that a reader who is new to the language can follow, and let understanding win over any single rule.

## Tone rules

- Understandability matters more than any one style rule. Apply the guide with judgement. Full conformance is not the goal.
- Users come first, and contributors count as users. Maintainer-focused documents are the exception.
- Write for readers with a wide range of experience, and for readers who are not native English speakers.
- Aim for correct but not fancy. Write like a newspaper article, not an academic paper.
- Do not use the guide to argue about who knows English better.
- Use singular "they" when a person's gender is unknown. Leave out gendered language when it is not needed.

## Banned phrases

- `repo` → repository
- `Macintosh` → Mac
- `Mac OS X` → macOS, unless you mean a specific older version
- `he or she` → they
- `his or her` → their

## Length

- The guide gives no sentence length target. The 8 to 20 words and the 30-word ceiling in this file are this file's own default, not the guide's.
- Use judgement on sentence length, as the guide asks for every rule. It sets no target.

## Formatting

- Use Title Case in h1 headings. Use sentence case for every other heading.
- Spell with British English, and use "licence" for the noun. Keep literal interface names such as a license stanza as they are.
- Use commas, colons or semicolons where another writer would use an em dash.
- Leave out the Oxford comma. Use a loose comma style and add one only when the sentence needs it.
- Offset a non-trivial subordinate clause with commas.
- Put one space after a full stop, not two.
- Write "e.g." and "i.e." directly. You need not put a comma after them. Read "e.g." as for example, and "i.e." as that is.
- Write Markdown in GitHub Flavoured Markdown. Keep one sentence on each source line, and do not wrap prose at a fixed width.
- Link to other documentation pages with a relative link to the Markdown file, such as FAQ.md.
- Set commands, code, and command names such as git and brew in fixed-width font. Mark placeholders in code with angle brackets.
- Write environment variables without a dollar sign outside code. Give the name, not the sign.
- Spell out technical words that the reader may not know. Introduce an abbreviation at its first use, unless it is near-universal among users.
- Capitalise list items consistently within each list. Use a full stop at the end of list items when most of them are complete sentences.
- Use a subordinate list item for a long, multi-sentence point, rather than a paragraph inside a list of fragments.
- Use the normal capitalisation for brand names. Do not add trademark or copyright symbols.

<!-- no-slop off -->

## Terminology

| Use | Not |
|---|---|
| repository | repo |
| pull request | Pull Request |
| check out (verb), checkout (noun) | checkout (verb) |
| Mac, macOS for all versions | Macintosh; Mac OS X for current versions |
| OS X or Mac OS X (older versions only) | macOS for a specific older version |
| licence (noun), license (verb) | license (noun) |
| RuboCop | Rubocop |
| homebrew/core (tap name, lower case, fixed width) | Homebrew/Core |
| BLAH (environment variable, no dollar sign outside code) | $BLAH |
| on a repository; at a URL | at a repository |

<!-- no-slop off -->

## Before and after

### Spelling and licence

**Before**

> Homebrew is free software, so you can use it however you like. The license is in the root of the repo.

**After**

> Homebrew is free software. You can use it however you like. The licence is in the root of the repository.

### Mac and repository

**Before**

> On a Macintosh, the repo is on GitHub, so grab it and checkout the branch you need.

**After**

> On a Mac, the repository is on GitHub. Check out the branch you need.

### Environment variable

**Before**

> Set $HOMEBREW_NO_ANALYTICS to 1 before you run the command — the repo has the details.

**After**

> Set HOMEBREW_NO_ANALYTICS to 1 before you run the command. It turns off sending analytics.

### Lists and commas

**Before**

> The tools that we support are brew, cask, and tap, and you can pick whichever one suits the job you have in mind, which is the thing that matters most when you first start out.

**After**

> The tools we support are brew, cask and tap. Pick the one you need for the job.
