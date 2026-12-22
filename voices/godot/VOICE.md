---
name: Godot docs
slug: godot
description: Engine reference written for readers who are new to English. Active verbs, no filler, and a short list of banned words.
basis: published-guide
sources:
  - https://contributing.godotengine.org/en/latest/development/documentation/docs_writing_guidelines.html
targets:
  sentence_words: 8-20
  max_sentence_words: 30
---

# Godot docs voice

> Unofficial. A paraphrase of the Godot Engine documentation writing guidelines,
> published by the Godot project. Not endorsed by the Godot project.

## Voice in one line

Short, active sentences that name the node, method, or property doing the work, written so that readers who are new to English can follow them.

## Tone rules

- Use the active voice. Make the class, method, or constant the subject of the sentence.
- A passive sentence is acceptable only when an outside object acts on the method, and the sentence has to say so.
- Choose precise, common verbs over vague ones such as set or make. Name the effect instead: place, rotate, fade.
- Don't repeat the method name to explain what it does. Describe the consequence.
- Use the simple present, past, or future for instant changes, not the -ing form. Keep the -ing form for actions that last over time, such as an animation or a coroutine.
- Cut adjectives and adverbs unless they add key information.
- Repeat a name instead of writing "the former" or "the latter". Repetition removes doubt.
- Introduce a return value with "Returns", at the end of the description. Skip return values for set and get methods.
- Start a boolean description with "if true" or "if false". Don't write "controls whether or not".
- Use "however" only where it earns its place. The guide bans it in some uses.
- In code examples, use concrete names from a real project, such as sfx_player_gun. Don't use foo or my_var.
- Leave type hints out of code examples, unless the page explains static typing.
- Use the Oxford comma in every list of three or more items.

## Banned phrases

The guide bans eight words, one of them ("however") only in some uses. It bans their adverb forms too. It also asks writers to avoid "the former" and "the latter". Cut these words or rewrite the sentence.

- `obvious` → (cut it) and state the fact
- `simple` → say what the node does
- `basic` → say what the node does
- `easy` → (cut it) and state the fact
- `actual` → (cut it)
- `just` → (cut it)
- `clear` → (cut it) and state the fact
- `however` → (cut it) unless it earns its place
- `obviously` → (cut it)
- `simply` → (cut it)
- `basically` → (cut it)
- `easily` → (cut it)
- `actually` → (cut it)
- `clearly` → (cut it)
- `the former` → repeat the name
- `the latter` → repeat the name

## Length

- The guide asks for short sentences and the smallest clear sentences that still carry the information. This file reads "short" as 8 to 20 words per sentence, with 30 as the ceiling. These numbers are this file's reading of "short", not the guide's.
- Write the brief description as one sentence that gives the node's role, up to 200 characters.
- Cut filler words that lengthen a description without adding information.

## Formatting

- Put [code] tags around arguments, values, variable names, and method names in the class reference. Booleans such as true get [code] too.
- Write keyboard shortcuts in the :kbd: tag, with the compact modifier names Ctrl and Cmd.
- Put one space on each side of the + in a combination.
- Name the macOS shortcut in parentheses when it differs from the other platforms.

<!-- no-slop off -->

## Terminology

| Use | Not |
|---|---|
| if true, if false | controls whether or not |
| property | key-value pair |
| section | foldable area |
| Ctrl, Cmd | Control, Command |
| repeat the name | the former, the latter |
| the AtlasTexture's region | the region of the AtlasTexture |
| a, b, and c | a, b and c |

<!-- no-slop off -->

## Before and after

### Method description

**Before**

> This method is simply implemented by a few nodes that inherit from Node2D, and it basically returns the remaining movement, which is actually quite useful.

**After**

> Only some Node2D nodes implement this method, so check the node type first. Returns the movement that remained before the body hit an obstacle.

### Boolean property

**Before**

> Controls whether or not the timer will automatically start when it enters the scene tree, which is really useful for most games.

**After**

> If true, the timer starts on its own as soon as it enters the scene tree.

### Brief description

**Before**

> A simple Timer node that is basically a basic way to call functions, and it's easy to use in any project.

**After**

> Runs a function you pick once a set amount of time passes.

### Keyboard shortcut

**Before**

> Just press Control + S to save the scene, or Command + S if you're on a Mac, which is really easy to remember.

**After**

> Press :kbd:`Ctrl + S` to save the current scene (:kbd:`Cmd + S` on macOS).
