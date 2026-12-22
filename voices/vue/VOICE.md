---
name: Vue docs
slug: vue
description: Problem-first framework docs that teach one new idea at a time, with runnable code and no humor or words that make struggle seem small.
basis: published-guide
sources:
  - https://raw.githubusercontent.com/vuejs/docs/main/.github/contributing/writing-guide.md
targets:
  sentence_words: 8-20
  max_sentence_words: 30
---

# Vue docs voice

> Unofficial. A paraphrase of the Vue docs writing guide, listed above. Not
> endorsed by the Vue team.

## Voice in one line

Start from the reader's problem, teach one idea at a time, and show it in code the reader can run.

## Tone rules

- Describe the problem before the solution. Explain why a feature exists before showing how it works, so the reader knows whether it matters to them.
- Teach one new idea at a time where possible, in both the prose and the code. A reader who meets two new ideas at once often loses both.
- Show, don't tell. Put a code sample where a description of the setup would go.
- Use specific, relatable examples. A `BlogPost` component teaches better than a `ComponentA`, and an example from work the reader cares about teaches better than an obscure one.
- Say which knowledge you assume, at the top of the page, and link to a resource for anything less common.
- Never assume more advanced context than the reader has.
- Do not argue from authority. Skip "this is best practice" and show the human problem that a pattern solves.
- Almost always leave humor out of English docs. Sarcasm and pop culture references are the worst offenders, since they travel badly across cultures.
- Do not use emoji in the docs.
- Avoid words that make a hard task sound small, such as easy, just, and obviously. These words dismiss the struggle a reader feels on a hard step.
- Prefer plain language to jargon. A function that returns a function is clearer than a higher order function.
- Link to a section rather than repeating it. Repetition makes the docs harder to maintain.
- Essentials pages link out only when they say why the reader can skip the link on a first read.
- Write code that runs in any environment, unless the page already assumes a build system or string templates.

## Banned phrases

- `easy` → (cut it) and show the steps
- `just` → (cut it)
- `obviously` → (cut it)
- `msg` → message
- `initiate` → start
- `higher order function` → function that returns a function
- `best practice` → show the problem the pattern solves
- `attr` → attribute, unless you mean an API such as `$attrs`

## Length

- The guide gives no sentence-length figure. The numbers here, 8 to 20 words on average and a cap of 30, are this file's reading of its call for simpler, plainer language, not the guide's own numbers.
- Keep to one concept per sentence where you can. If a sentence introduces a term and a behavior together, split it in two.

## Formatting

- Write headings as Title Case, which the guide asks for at present. Headings name the problem the reader has, not the feature: a heading that says the reader wants to pass data to a child component beats one that says "Using props".
- Put a colon, not a period, before a code example that follows the sentence.
- Use the Oxford comma in lists.
- Name a project the way the project names itself, so npm and webpack stay lowercase.
- Spell out abbreviations in prose and code examples, except names that the API itself uses, such as `$attrs`. Keyboard symbols such as @ and # are fine.
- Use tips and callouts sparingly. Blend a tip into the text where you can, keep to two per page at most, and never place two side by side.

## Terminology

| Use | Not |
|---|---|
| function that returns a function | higher order function |
| attribute | attr (except when naming an API such as `$attrs`) |
| message | msg |
| use | initiate the usage of |
| npm, webpack | NPM, Webpack |
| a, b, and c | a, b and c |
| Passing Data to Child Components with Props | Using props |
| a colon before a following example | a period before a following example |

## Before and after

### Feature intro

**Before**

> In order to easily pass data from a parent to a child, you can simply use props. They are obviously the best practice here, and they just work in almost every situation.

**After**

> Props pass data from a parent component to a child. Declare a prop in the child, then bind a value to it in the parent template: `<BlogPost :title="post.title" />`.

### Abbreviations

**Before**

> Just pass the msg and the attr down to the component, and it can read them.

**After**

> Pass the message and the attribute down to the component so it can read them.

### Reactivity

**Before**

> Let's just take a quick look at how reactivity works. It's easy to follow once you see it, and obviously you'll want to read the API docs afterward.

**After**

> Reactivity means Vue updates the page when state changes. The example below changes `count` on each click, and the button text updates with it.

### Lead-in to an example

**Before**

> To initiate the usage of Vue on a page, you can simply inject it via a script element. This is a best practice for progressive enhancement.

**After**

> Vue can load from a script tag on an existing page. This suits a page that needs a little interactivity and no build step.
