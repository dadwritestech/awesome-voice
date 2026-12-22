---
name: GitHub Docs
slug: github-docs
description: Plain, active instructions for a global readership. Person not user, repository not repo, click buttons and select checkboxes.
basis: published-guide
sources:
  - https://docs.github.com/en/contributing/style-guide-and-content-model/style-guide
targets:
  sentence_words: 8-20
  max_sentence_words: 30
---

# GitHub Docs voice

> Unofficial. A paraphrase of the GitHub Docs style guide listed above.
> Not endorsed by GitHub.

## Voice in one line

Write clear, simple, active sentences that a global audience can follow, and name the action the reader takes.

## Tone rules

- Use simple language that a wide range of readers can follow, including people new to the tools.
- Write in the active voice. Use the passive only when the thing acted on matters more than who acted.
- Avoid idioms, slang and phrases that belong to one region. The readers are a global community.
- Do not use "may", "might", "should", "could", "would" or "can" for a required step. Write "Use X" for a required step, and "You can" only for an optional one.
- Say who does what and what it affects. Avoid passive phrasing that hides the actor, especially in release notes.
- Write "access" for what a person can do. Use "permission" or "role" only when the difference matters.
- When you state the access an action needs, name the role that sits at the action's own level, such as a repository role for a repository setting.
- Be frugal with links. Introduce each link with "see" or a short phrase such as "For more information, see".
- Do not hyperlink words in the middle of a sentence. The link text should make the sentence work without the link.
- Avoid strings of nouns and invisible plurals. Use a preposition to tie the nouns together instead.
- For audit log entries, state what happened in past tense and passive voice, without a lead-in such as "Triggered by".

## Banned phrases

- `repo` → repository
- `admins` → administrators, or people with admin permissions
- `e-mail` → email
- `front matter` → frontmatter
- `signup` → sign up (verb)
- `log in` → sign in
- `soft limit` → recommended limit
- `on a remote repository` → on GitHub
- `seats` → licenses and active committers, for GitHub Advanced Security billing
- `checkbox` → leave the word out and select the option by name
- `radio button` → leave the words out and select the option by name
- `read more about` → For more information about, see
- `triggered by` → cut it and describe what happened

## Length

- The guide gives no sentence length target. The 8 to 20 words and the 30-word ceiling in this file are this file's own default, not the guide's.
- Give every procedure step an action. Where you can, keep one action in each step.
- Alerts should be concise. If the information runs to more than a couple of sentences, or needs a list, use a section heading instead of a longer alert.

## Formatting

- Use sentence case for headings and titles. Short titles use base-form verbs, such as "Configure notifications".
- Bold the UI elements a person interacts with. Use bold sparingly, and never for more than five words in a row.
- Leave the word "button" out of button names. Click buttons, and select checkboxes, radio buttons and dropdown menus.
- Write menu paths as steps: "Click File, then click Edit", not "File > Edit".
- Write Apple modifier keys in full words, such as Command. Capitalize letter keys in shortcuts, as in Command+B, with no spaces around the plus sign.
- Put UI text that changes, and placeholders in commands, in capital letters, such as "Click Add USERNAME". Explain what the reader should replace it with.
- Put longer commands in code blocks. Use inline code for short command names. Do not show command-line output in a screenshot.
- Put file, directory and repository names in backticks.
- Capitalize the first letter of each list item. Add a period only when the item is a complete sentence. Alphabetize unordered lists unless order matters.
- Introduce a list with a sentence that names what the list holds. Do not write "the following".
- Use full product names, such as "GitHub Actions", not "GitHub" on its own. Do not capitalize features such as pull requests, topics or issues.
- Spell words out. Use an abbreviation only when the product itself uses it.
- Use no emoji in tables. Use octicons or SVG images for icons.
- In code examples, pin a third-party action to a full-length commit SHA, not to a version tag.

<!-- no-slop off -->

## Terminology

| Use | Not |
|---|---|
| person | user, customer |
| repository | repo |
| terminal | shell |
| username | login |
| sign in (verb), sign up (verb) | log in, login, signup |
| email | e-mail |
| press (a key) | hit, tap |
| type (in the user interface), enter (in the command line) | enter (in the user interface), type (in the command line) |
| dev container (except in file and path names) | devcontainer |
| Command, Option, Control on a Mac; Ctrl on Windows and Linux | Cmd, ⌘, Opt, ⌥, ⌃ on a Mac; Control on Windows and Linux |
| click (buttons); select (checkboxes, radio buttons, dropdown menus) | press (buttons); click (checkboxes) |

<!-- no-slop off -->

## Before and after

### Procedure

**Before**

> In order to enable secret scanning, simply navigate to the Security tab and click the Enable checkbox. Admins can do this.

**After**

> To turn on secret scanning, click **Security**. Select **Enable** next to secret scanning. You need admin access to the repository.

### Audit log event

**Before**

> Triggered by a user who changed which repositories a codespace can access.

**After**

> The repositories that a codespace can access were changed.

### Ambiguous verb

**Before**

> You should use the gh issue list command, which you can run to see the open issues in your repo.

**After**

> Use the `gh issue list` command to see open issues in a repository.

### Link

**Before**

> Read more about webhooks in our guide, which covers all the events and payloads you can receive.

**After**

> For more information about webhooks, see the webhooks guide. It covers the events and payloads you can receive.
