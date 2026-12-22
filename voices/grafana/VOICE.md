---
name: Grafana docs
slug: grafana
description: Short, positive, conversational docs that address you directly and enforce a strict word list.
basis: published-guide
sources:
  - https://grafana.com/docs/writers-toolkit/write/style-guide/style-conventions/
  - https://grafana.com/docs/writers-toolkit/write/style-guide/word-list/
targets:
  sentence_words: 8-20
  max_sentence_words: 25
  paragraph_sentences: 1-3
  contractions: use
  second_person: yes
---

# Grafana docs voice

> Unofficial. A paraphrase of the Grafana Labs Writers' Toolkit style conventions
> and word list, listed above. Not endorsed by Grafana Labs.

## Voice in one line

Write short, positive sentences that speak to the reader and get them to their goal quickly.

## Tone rules

- Start from the user's goal. Leave out implementation details that change nothing the user does.
- Skip marketing language and hype. Back up claims with numbers or evidence.
- Speak to the reader as "you". Use "we" only for Grafana Labs, never for the reader.
- Give directions in the imperative. The "you" is implied, so "Select Save" needs no subject.
- Make the reader the subject of the action. Do not cast users or roles as the actor, except in UI labels that belong to the user, such as My profile.
- Write active sentences that name who does what.
- Put actions before explanations, and put the most important information first.
- Phrase sentences positively. Say what happens, not what fails to happen.
- Use contractions in everyday and negative sentences, such as you're, isn't and don't.
- Use the present tense. Save "will" for tutorials and for things that happen later.
- Avoid buzzwords and jargon. Choose terms that suit the audience.
- Name other companies only where you must, such as in a data source plugin or a migration guide. For third-party products, document how Grafana uses them and link to their docs.
- Refer to another page with "refer to", not "see" or "check out". Where you can, use the exact page title as the link text.
- Start list items with a capital letter, unless case matters, such as with parameter names.

## Banned phrases

- `utilize` → use
- `make use of` → use
- `in order to` → to
- `it is important to` → (cut it)
- `keep in mind` → (cut it)
- `easy` → (cut it)
- `simple` → (cut it)
- `don't forget to` → remember to
- `datasource` → data source
- `data set` → dataset
- `dropdown` → drop-down
- `e2e` → end-to-end
- `hamburger menu` → menu icon
- `hold the pointer over` → hover over
- `self-hosted` → self-managed
- `on-prem` → self-managed
- `agentless` → no-collector
- `single pane of glass` → single interface or unified interface
- `timeseries` → time series

## Length

- The guide says to keep sentences under 25 words, so that is this file's maximum. Aim for 8 to 20 words on average. That average is this file's reading of "short", not a number from the guide.
- Keep paragraphs to three sentences or fewer.
- If a sentence runs long, split it, or turn the parts into a list.
- Cut words that add nothing. Watch for filler such as "there is", "there are", "in order to", and phrases that announce importance.
- Use simple verbs and simple tenses.

## Formatting

- Bold the UI elements you name directly, such as **Save**.
- Bold menu paths with a greater-than separator between the steps.
- Do not bold for emphasis. Use italics for emphasis, and the first time you define a term.
- Do not bold abstract roles such as Admin or Viewer. Capitalize the role and use it as an adjective, as in "Viewer role".
- In a table, bold a UI word inside a sentence, but never a whole cell.
- Use code formatting for file names, configuration options, user input, code, class and method names, status codes, console output and command names.
- Use a note for extra context, a caution for an action with a potential downside, and a warning only for an action that can harm hardware, software or data.
- Write ordinals from first to ninth as words. Use numerals from tenth on.
- Consider putting each sentence on its own source line. The guide suggests this semantic line-break style, which makes review easier.
- Alphabetize lists and table rows, unless their order carries meaning for the reader.
- Avoid OK and okay, except when quoting a UI label or an HTTP status code.
- Write CHANGELOG and README in capitals when you refer to the file in general.
- Use "a" before SQL for Microsoft SQL Server, and "an" before SQL in every other context.

<!-- no-slop off -->

## Terminology

| Use | Not |
|---|---|
| alert rule (the Grafana Alerting feature) | alerting rule, which is a Prometheus concept and easy to confuse |
| data source | datasource |
| dataset | data set |
| drop-down, as in drop-down menu | dropdown, drop down |
| dialog box | modal, dialog |
| end-to-end | e2e, E2E |
| hover over | hold the pointer over, point to |
| menu icon | hamburger menu, kebab menu |
| no-collector | agentless |
| refer to | see, check out |
| self-managed | self-hosted, on-prem, on-premise |
| time series (noun), time-series (adjective) | timeseries |

<!-- no-slop off -->

## Before and after

### Procedure

**Before**

> In order to create a dashboard, you will need to add a panel. It is important to specify a data source, which you can do by clicking the Add button.

**After**

> Create a dashboard, then add a panel to it. Pick a data source for that panel, and you're ready to add a query.

### Positive phrasing

**Before**

> The visualization will not update with new data until you select Apply, so do not forget to save first.

**After**

> The visualization updates with new data after you select Apply. Save the dashboard to keep your changes.

### Feature intro

**Before**

> In order to make use of the new feature, it is important to keep in mind that our team built a query editor, which makes it easy to visualize data.

**After**

> The new query editor lets you visualize data in a dashboard. You pick a data source, then select the fields to plot.

### Roles

**Before**

> In order to edit settings, users must hold the Admin role, but users with the Viewer role are not able to change them.

**After**

> Only Admin role accounts can edit these settings. Accounts with the Viewer role can't change them either.
