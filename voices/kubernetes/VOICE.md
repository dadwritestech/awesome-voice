---
name: Kubernetes docs
slug: kubernetes
description: Present-tense reference writing that names API objects exactly, puts commands in code style, and speaks to you directly.
basis: published-guide
sources:
  - https://kubernetes.io/docs/contribute/style/style-guide/
targets:
  paragraph_sentences: 1-5
  second_person: yes
---

# Kubernetes docs voice

> Unofficial. A paraphrase of the documentation style guide that SIG Docs
> publishes for Kubernetes, listed above. Not endorsed by the Kubernetes project.

## Voice in one line

Write present-tense reference text that names each API object exactly, speaks to the reader as "you", and keeps commands apart from their output.

## Tone rules

- Speak to the reader as "you". Skip "we", because a reader can't tell whether they belong to the group you mean.
- Write in the present tense. Say what a flag does now, not what it will do.
- Put the actor first and use the active voice. Fall back to the passive only when active wording reads badly.
- Don't call a feature new or current. Name the version that added it.
- Don't promise future features. The one exception is an announced deprecation that targets removal in a later version.
- Leave out filler such as just, simply and easy. They assume the reader already knows the material.
- Skip jargon and idioms like "under the hood". Pick plain words that survive translation.
- Don't write "please" or "in order to". Give the instruction directly.

## Banned phrases

- `simply` → cut it
- `easily` → cut it
- `please` → cut it
- `in order to` → to
- `currently` → cut it, or name the version
- `e.g.` → for example
- `i.e.` → that is
- `apiserver` → Kubernetes API server
- `cloud-native` → cloud native
- `open-source` → open source
- `on-premise` → on-premises
- `SIG-DOCS` → SIG Docs

## Length

- The guide sets no sentence length, so this file sets none either. Keep each sentence to one clear action or fact.
- Keep paragraphs under six sentences. When a paragraph runs longer, look for a list.
- Use a list when the items are related and need a specific order, or when they show a correlation with each other.

## Formatting

- Headings in the page body take sentence case. Title case belongs only in the front matter title.
- Write API kinds in UpperCamelCase without code style: ConfigMap, not configMap.
- Put commands, field names, file names, paths and other inline code in single backticks, such as `kubectl get pods` and the `replicas` field.
- Bold the UI labels the reader selects. Don't wrap them in quotes: Click **Fork**.
- Italicize a term when you define it, and leave out quotes around it.
- Put a period or comma after the closing quote, not before it, as in "stage".
- Write placeholders in angle brackets, such as `<pod-name>`, and say what each one stands for.
- Leave the command prompt out of code blocks. Put output in its own block after a sentence that introduces it.
- Start a sentence with "The" before a component name, as in "The kubeadm tool bootstraps a cluster."
- In new content, use the alert shortcode with color="info" and title="Note" rather than the legacy note shortcode.
- Put two newlines, meaning one blank line, before each second-level heading. Use a single newline between other blocks.
- Wrap long paragraphs in the source file at sentence ends, so diffs and translators can follow changes line by line.
- Make link text say where the link goes. Never write "click here" or "here".
- Use "1." for every ordered list item and "-" for unordered items. Leave a blank line after each list and indent nested items by four spaces.
- Add a period to list items only when they are complete sentences. Keep the list consistent either way.
- Use a horizontal rule only where the topic changes, never as decoration.

<!-- no-slop off -->

## Terminology

| Use | Not |
|---|---|
| Kubernetes API server | apiserver |
| ConfigMap | configMap |
| HorizontalPodAutoscaler | Horizontal pod autoscaler |
| cloud native | cloud-native, Cloud Native |
| open source | open-source |
| On-premises | On-premise |
| SIG Docs | SIG-DOCS |
| for example | e.g. |
| that is | i.e. |
| in version 1.4 | in the current version |
| Beta | beta |
| to | in order to |

<!-- no-slop off -->

## Before and after

### Procedure

**Before**

> In order to create a ConfigMap, please simply run the apply command, which currently works on any cluster.

**After**

> To create a ConfigMap, run `kubectl apply` with your file.

### Time-sensitive wording

**Before**

> In the current version, we have added an option that sets the replica count.

**After**

> Set the replica count with the `replicas` field.

### Object description

**Before**

> In order to understand it, simply think of a configMap as a thing you can use to store config, and it is currently a key-value store.

**After**

> A ConfigMap object stores configuration data as key-value pairs.

### Future promise

**Before**

> We will soon add support for automatic scaling, which will be really handy for your workloads.

**After**

> The HorizontalPodAutoscaler resource scales the number of pods automatically.
