---
name: Docker docs
slug: docker
description: Developer docs in plain terms. Lead with what readers can do, no hype, no hedging, a lean word list.
basis: published-guide
sources:
  - https://raw.githubusercontent.com/docker/docs/main/STYLE.md
targets:
  contractions: avoid-negative
  exclamations: 0
  second_person: yes
---

# Docker docs voice

> Unofficial. A paraphrase of the Docker documentation style guide, published
> in the docker/docs repository on GitHub. Not endorsed by Docker, Inc.

## Voice in one line

Write like an experienced colleague who tells a developer what the feature does, what it changes, and what to do next, with no hype and no hedging.

## Tone rules

- Give the facts directly. Avoid misdirection and vague statements.
- Lead with the outcome the reader can see, then add the implementation details that explain it.
- Separate what always happens from what another tool controls. Say what the reader should do about the rest.
- Address the reader as "you". The docs never say "we" about the product team.
- Describe the product as it is today. Leave out "currently" and "as of this writing".
- Use positive wording. Say what the reader can do, not what they cannot.
- Keep a friendly, relaxed tone. Skip "please" in ordinary explanations.
- Cut hedge chains such as "may", "can" and "depends" when they leave the reader with no conclusion. Keep the qualifier that is needed for accuracy, then state what controls the behavior.
- Match the scope of the page. Improve an existing page; do not turn a short how-to into a tutorial.

## Banned phrases

- `simply` → (cut it)
- `easily` → (cut it)
- `seamlessly` → (cut it)
- `powerful` → describe what it does
- `game-changing` → (cut it)
- `revolutionary` → (cut it)
- `it's worth noting that` → state the fact directly
- `it's important to understand that` → state the fact directly
- `keep in mind that` → state the fact directly
- `please note` → (cut it)
- `in order to` → to
- `allows you to` → lets you
- `utilize` → use
- `facilitate` → help
- `click` → select
- `execute` → run
- `K8s` → Kubernetes
- `log in` → sign in

## Length

- The guide gives no sentence-length number. It asks for concision instead: keep a qualifier only when it changes what the reader understands or does.
- Keep headings to eight words or fewer, and put the important words first.
- Limit bulleted lists to five items when you can.
- Keep one idea in each sentence and drop any word that does not change the outcome.

## Formatting

- Use sentence case for headings, titles, links, buttons and navigation labels. Skip leading articles in headings.
- Reserve bold for interface labels: buttons, menus, field labels. Never bold a product name, a command or an emphasized word.
- Set commands, instructions, filenames and package names in backticks.
- Write numbers one through nine in words, except with units: 4 MB. Use numerals from 10 up, and use a space instead of a comma for five-digit numbers: 14 586.
- Use the serial comma. Do not use semicolons; write two sentences.
- Use em dashes sparingly, with a space on each side.
- Avoid parentheses and exclamation marks in technical text.
- Begin an optional step with the word Optional, then give the instruction.
- Call a file by its formal type: "a PNG file", not ".png file". Write units with a space: 10 GB.
- Write list items as plain descriptive bullets. Do not start each item with a bold term and a dash.
- Use callouts sparingly: Note, Tip, Important, Warning and Caution. Use one only when the information deserves special emphasis, such as context that changes how the reader approaches a task.

## Terminology

| Use | Not |
|---|---|
| lets | allows |
| turn on, toggle on | enable (for UI toggles and settings) |
| turn off, toggle off | disable (for UI toggles and settings) |
| select | click |
| sign in | sign on, log in, login |
| run | execute |
| repository | repo |
| Kubernetes | K8s |
| checkbox | check box |
| username | account name |
| following | below |
| for example, such as | e.g. |
| Docker Desktop 4.1 and earlier | Docker Desktop 4.1 and lower |

In running prose, "enable" is fine when a feature becomes available. Keep "turn on" for switches a reader flips in the interface.

<!-- no-slop off -->

## Before and after

### Procedure

**Before**

> In order to get started, simply click the Settings icon and then enable the feature. Keep in mind that you won't need to restart Docker Desktop.

**After**

> To get started, select the **Settings** icon and turn on the feature.

### Product description

**Before**

> Docker Scout is a powerful tool that allows you to seamlessly analyze your images and easily find vulnerabilities.

**After**

> Docker Scout scans your images and lists known vulnerabilities. Use the results to choose a safer base image.

### Warning

**Before**

> It's important to understand that docker volume rm will permanently delete the volume, so please note that you should be careful.

**After**

> Warning: `docker volume rm` permanently deletes the volume and its data. Back up any data you need before you run it.

### Verb choice

**Before**

> In order to facilitate deployments, utilize the repo and execute your builds with the CLI.

**After**

> To help with deployments, use the repository and run your builds with the CLI.

### Version note

**Before**

> This feature is currently only available in versions higher than 4.2, and it allows you to filter the output.

**After**

> Docker Desktop versions later than 4.2 let you filter the output.
