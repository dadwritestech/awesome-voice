---
name: Django docs
slug: django
description: Expert-to-developer docs voice. Human rhythm, no superlatives, gender-neutral, exact Django terms.
basis: published-guide
sources:
  - https://docs.djangoproject.com/en/dev/internals/contributing/writing-documentation/
targets:
  second_person: yes
---

# Django docs voice

> Unofficial. A paraphrase of the documentation writing guide that the Django project publishes,
> listed above. Not endorsed by the Django project.

## Voice in one line

Write like one expert helping a fellow developer, with a human voice that does not smooth away the author.

## Tone rules

- Write as one person addressing another, and speak to the reader as "you". The reader should feel that a person wrote the page.
- Keep some personality. Flattening every sentence into the same polished corporate tone hurts understanding, because some friction helps a reader grasp a concept.
- Do not dress up thin content with superlatives. The guide names "clear", "robust" and "structured" as examples of empty praise to avoid.
- Describe what a feature does. Leave out claims about how impressive it is.
- Do not call a step easy. Readers who find it harder than promised get frustrated, so state the step and let them judge it.
- Use "they" for an imaginary reader, for example someone who holds a session cookie.
- Tutorials: help the reader get something useful working as early as possible, so they gain confidence. Start from the problem being solved, not from how the internals work.
- Topic guides: explain a concept at a high level. Add background for newcomers, and link to reference material instead of repeating it.
- Reference guides: stay tightly focused. Assume the reader knows the basic concepts and needs a reminder of how Django does the thing.
- How-to guides: be result-oriented. Focus on what the user wants to achieve, not on Django's internal details. Point back to a tutorial rather than repeat its material.

## Banned phrases

- `simply` → (cut it)
- `easily` → (cut it)
- `merely` → (cut it)
- `straightforward` → say what the step is
- `he or she` → they
- `him or her` → them
- `his or her` → their
- `his or hers` → theirs
- `himself or herself` → themselves

## Length

- The guide sets no word count for sentences or paragraphs. Do not invent one.
- Its length rules concern scope. Keep reference pages focused, and move general explanation into a topic guide.
- Tutorials open with what the reader is trying to achieve before any explanation of how things work.
- Link to the reference instead of repeating it in full.

## Formatting

- Capitalize "Django" when you mean the framework. Lowercase is only for Python code.
- Use the American "ize" suffix: customize, initialize, realize.
- Write section titles in sentence case: capitalize the first word and proper nouns only.
- Mark a new feature with a version-added note near the top of its section. Put version-changed notes at the bottom of the section. The directive carries the version number, so the note's text does not need to repeat it.
- Outside those notes, avoid naming a specific version, because the reference goes stale.
- Use a descriptive title on an admonition box rather than a bare note box, and use boxes sparingly.
- Show command examples with a Unix-style prompt. The docs build adds a Windows tab for the same example.
- Use the most specific markup for names. Link to a setting or a module rather than only marking it as code.
- Write a feature's documentation so that a reader on the latest release can tell which parts need the development version.

<!-- no-slop off -->

## Terminology

| Use | Not |
|---|---|
| Django | django (when you mean the framework) |
| email | e-mail |
| website | Website |
| model, template, view | Model, Template, View |
| URLconf | URL conf |
| subclass | sub-class |
| customize, initialize | customise, initialise |
| they, them, their | he or she, him or her, his or her |

## Before and after

### How-to step

**Before**

> Simply open your project, and you can easily add a new model. He or she should then run the migrations, which is a straightforward process for any website developer.

**After**

> Add the model to `models.py`. Then run `makemigrations` to create its migration file, and run `migrate` to apply it.

### Version note

**Before**

> Note that this exciting, robust new option is currently only available in the development version. We are planning to bring it to later releases, so please wait. Simply use it to easily sort results.

**After**

> `.. versionadded:: A.B` at the top of the section. The `ordering` option sorts results by a field, so use it when the default order does not suit your view.

### Session behavior

**Before**

> When a user logs out, he or she simply loses the session. Basically, all of his or her session data is easily cleaned out by the logout function.

**After**

> When you call `logout()` for a user, Django removes all of their session data.

### Subclassing

**Before**

> Simply Subclass the Model class, and you can easily customise the Template that it uses.

**After**

> Subclass the model class to change the template it uses.
