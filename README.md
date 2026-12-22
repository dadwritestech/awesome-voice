<p align="center">
  <img src="assets/banner.png" width="880" alt="Quill, a red parrot with round glasses and a pencil, next to the words: Make your agent stop writing like AI. Seamless, robust, and whether you're a beginner or an expert are crossed out in red.">
</p>

<p align="center">
  <a href="https://dadwritestech.github.io/awesome-voice/"><img src="assets/button-score.svg" height="44" alt="Score your text"></a>
  <a href="#install-the-checker"><img src="assets/button-install.svg" height="44" alt="Install the checker"></a>
  <a href="#choose-a-voice"><img src="assets/button-voices.svg" height="44" alt="Browse 35 voices"></a>
  <a href="evidence/EVIDENCE.md"><img src="assets/button-evidence.svg" height="44" alt="See the evidence"></a>
</p>

<p align="center">
  <a href="https://github.com/dadwritestech/awesome-voice/actions/workflows/test.yml"><img src="https://img.shields.io/github/actions/workflow/status/dadwritestech/awesome-voice/test.yml?branch=main&label=tests&style=flat-square&labelColor=1d1a16" alt="Test status"></a>
  <a href="https://www.npmjs.com/package/@dadwritestech/no-slop"><img src="https://img.shields.io/npm/v/%40dadwritestech%2Fno-slop?style=flat-square&labelColor=1d1a16&color=c4321f" alt="npm version"></a>
  <a href="https://github.com/dadwritestech/awesome-voice/releases/latest"><img src="https://img.shields.io/github/v/release/dadwritestech/awesome-voice?style=flat-square&labelColor=1d1a16&color=1f4e8c" alt="Latest release"></a>
  <a href="#license"><img src="https://img.shields.io/badge/license-MIT%20%2B%20CC%20BY%204.0-5d554a?style=flat-square&labelColor=1d1a16" alt="License: MIT for code, CC BY 4.0 for voices"></a>
</p>

# Awesome voice

Readers stop trusting a page when it sounds machine-written. This repository
helps you fix that in two ways:

- The no-slop checker finds AI-writing tells in your text and suggests a fix for each one.
- A `VOICE.md` file tells your agent how to write, based on a style guide that you choose.

<p align="center">
  <img src="docs/demo.gif" alt="The slop-score page marks AI tells in a paragraph and grades it F">
</p>

To see your own grade, paste some text into the
[slop-score page](https://dadwritestech.github.io/awesome-voice/). The page
runs in your browser and doesn't upload anything.

## Install the checker

You can run the checker inside Claude Code, on the command line, or in GitHub
Actions.

### Claude Code

To add the plugin, run these commands in Claude Code:

```text
/plugin marketplace add dadwritestech/awesome-voice
/plugin install no-slop@awesome-voice
```

After Claude writes a Markdown or text file, a hook checks what it wrote. If
the hook finds tells, Claude gets the list and rewrites those lines before you
read them.

The plugin also adds two commands. Use `/slop` to check a file yourself, and
use `/voice` to add a voice to your project. For the settings, see the
[plugin guide](plugin/README.md).

### Command line

To check files from a terminal, run the npm package. It needs Node.js 16 or
later and has no dependencies.

```bash
npx @dadwritestech/no-slop README.md docs/*.md
```

The output lists each tell with its line number and a fix. To make the command
fail when a file grades worse than B, add `--max-grade B`. To check text from
another command, pass `-` as the file name.

### GitHub Actions

To check your docs on every run, add these steps to a workflow:

```yaml
- uses: actions/checkout@v4
- uses: dadwritestech/awesome-voice@v0.2.0
  with:
    files: "*.md docs/**/*.md"
    max-grade: C
```

### Skip a passage

If you quote bad writing on purpose, put `<!-- no-slop off -->` before the
passage and `<!-- no-slop on -->` after it. To turn off one tell for a whole
project, add its ID to a `.slopignore` file.

## Add a voice to your project

Any agent that reads `AGENTS.md` or `CLAUDE.md` can follow a voice file.

1. Copy a voice into the root of your project:

   ```bash
   curl -o VOICE.md https://raw.githubusercontent.com/dadwritestech/awesome-voice/main/voices/no-slop/VOICE.md
   ```

2. Add this line to `AGENTS.md` or `CLAUDE.md`:

   ```markdown
   When you write any prose (docs, UI text, errors, release notes), follow VOICE.md.
   ```

3. To check a draft against the voice, clone this repository and run the scorer:

   ```bash
   python score/voicescore.py check --voice gov-uk docs/release-notes.md
   ```

This README follows the
[Google developer docs voice](voices/google-developer/VOICE.md).

## Choose a voice

There are 35 voices. If you don't have a house style, start with `no-slop`,
which comes from the measurements in this repository. The Stripe voice is based
on Stripe's public docs, and every other voice paraphrases a published style
guide.

### Start here

| Voice | In one line |
|---|---|
| [No slop](voices/no-slop/VOICE.md) | Plain, specific prose with none of the measured tells. |

### Product and brand

| Voice | In one line |
|---|---|
| [Adobe](voices/adobe/VOICE.md) | Short, honest product copy with no exclamation marks, emoji or ampersands. |
| [Apple](voices/apple/VOICE.md) | Informal, friendly docs. Click, press and drag each mean one thing. |
| [Atlassian](voices/atlassian/VOICE.md) | Bold and practical, with a wink only when things go well. |
| [IBM Carbon](voices/ibm-carbon/VOICE.md) | Friendly interface copy in sentence case, with few courtesy words. |
| [Intuit](voices/intuit/VOICE.md) | Plain product writing for money and tax, with a strict word list. |
| [Mailchimp](voices/mailchimp/VOICE.md) | Plainspoken, warm, quietly funny. Never oversells. |
| [Microsoft](voices/microsoft/VOICE.md) | Warm and relaxed, crisp and clear. Bigger ideas, fewer words. |
| [Monzo](voices/monzo/VOICE.md) | Warm, plain bank writing. Wit stays in the marketing. |
| [Shopify Polaris](voices/shopify-polaris/VOICE.md) | Lean interface copy that starts with the verb. |

### Developer docs

| Voice | In one line |
|---|---|
| [Docker docs](voices/docker/VOICE.md) | Leads with the outcome. No hype, no hedging. |
| [Elastic](voices/elastic/VOICE.md) | Friendly but precise, with a tone that shifts by content type. |
| [GitHub Docs](voices/github-docs/VOICE.md) | Plain, active product docs: person, not user. Click buttons, select checkboxes. |
| [GitLab docs](voices/gitlab-docs/VOICE.md) | Concise task docs with a strict word list: select, not click. |
| [Google developer docs](voices/google-developer/VOICE.md) | A knowledgeable friend explaining an API. Conversational, not cute. |
| [Grafana](voices/grafana/VOICE.md) | Short, positive docs that speak to you, with a strict word list. |
| [Kubernetes](voices/kubernetes/VOICE.md) | Present-tense reference that names API objects exactly. |
| [MDN](voices/mdn/VOICE.md) | Precise web reference with strict rules for numbers and code. |
| [Red Hat docs](voices/red-hat/VOICE.md) | Minimalist enterprise docs. No contractions, a check after every task. |
| [Stripe docs](voices/stripe-docs/VOICE.md) | Precise and calm. Names the exact error. |
| [Ubuntu](voices/ubuntu/VOICE.md) | Plain docs that write release names and UI labels the official way. |

### Open source projects

| Voice | In one line |
|---|---|
| [Django](voices/django/VOICE.md) | Developer to developer, with no superlatives. Singular they. |
| [Godot](voices/godot/VOICE.md) | Written for readers new to English: active verbs and no filler. |
| [Homebrew](voices/homebrew/VOICE.md) | British spelling, judgement over rules, no Oxford commas or em dashes. |
| [PostgreSQL](voices/postgresql/VOICE.md) | Terse error messages: one factual line, then detail and a hint. |
| [Python docs](voices/python-docs/VOICE.md) | Affirmative reference prose, split by page type. No Latin abbreviations. |
| [Vue](voices/vue/VOICE.md) | Starts with the problem and teaches one new idea at a time. |

### Public services

| Voice | In one line |
|---|---|
| [18F](voices/18f/VOICE.md) | Friendly U.S. government writing. The guide was archived in January 2025. |
| [Australian Government](voices/australian-government/VOICE.md) | Plain government writing with digits from 2 up and spaced en dashes. |
| [Canada.ca](voices/canada-ca/VOICE.md) | Plain federal web writing: "may" for permission, "must" for the law. |
| [GOV.UK](voices/gov-uk/VOICE.md) | Plain English for public services. Short sentences, `cannot` instead of `can't`. |
| [NHS](voices/nhs/VOICE.md) | Calm, plain health information that speaks to you and avoids "should". |

### News and reference

| Voice | In one line |
|---|---|
| [BBC News](voices/bbc-news/VOICE.md) | Facts first, opinions attributed. Names the day, never "yesterday". |
| [The Guardian](voices/guardian/VOICE.md) | Active news prose with no exclamation marks. Global heating, not global warming. |
| [Wikipedia](voices/wikipedia/VOICE.md) | Encyclopedic and impersonal. Facts carry the argument. |

<!-- no-slop off -->

The voices disagree with each other, so choose the one that fits your readers.
GOV.UK avoids negative contractions because some readers misread them. Google
recommends them because readers can miss a lone "not". Atlassian's guide uses
words that the no-slop list flags, such as "seamless" and "empower".

<!-- no-slop on -->

## See what a voice changes

This is what `gemma-4-12b` wrote when asked for a welcome email for a
project-management app:

<!-- no-slop off -->

| Without VOICE.md | With Mailchimp VOICE.md |
|---|---|
| Welcome to the team! We're thrilled to have you on board. [App Name] is designed to help you streamline your workflow, track your milestones, and crush your goals without the stress. Whether you're managing a small team or a massive project, we're here to make your life easier. | We're glad you're here. You can now start organizing your projects and keeping your team on track. Most people begin by creating their first project board. It takes about 2 minutes to set up your workspace and invite your coworkers. |

<!-- no-slop on -->

The benchmark gave the model 4 prompts with and without each voice file, and
took 2 samples of each at temperature 0.7. The fit score runs from 0 to 100 and
shows how closely the text follows the measurable rules in the file. With the
file loaded, 32 of the 35 voices scored higher, and the median gain was 10
points.

- Banned phrases fell from 100 to 1, added up over all 35 voices.
- Half of the 8 samples without a voice had an emoji, and half had an exclamation mark. Of the 280 samples with a voice, none had an emoji and 13 had an exclamation mark.
- Contractions are the weak spot. 18 voices ask for them, and in 6 of those the model used fewer with the file than without it. That's the main reason Ubuntu, MDN, and the Australian Government scored lower.

<details>
<summary>Scores for all 35 voices</summary>

| Voice | Fit without | Fit with | Change | Banned-phrase hits |
|---|---:|---:|---:|---|
| Apple | 71 | 98 | +27 | 4 → 0 |
| BBC News | 75 | 100 | +25 | 0 → 0 |
| Docker docs | 77 | 99 | +22 | 4 → 0 |
| PostgreSQL | 81 | 100 | +19 | 2 → 0 |
| The Guardian | 81 | 100 | +19 | 0 → 0 |
| Wikipedia | 82 | 100 | +18 | 0 → 0 |
| Shopify Polaris | 81 | 97 | +16 | 8 → 1 |
| Google developer documentation | 82 | 96 | +14 | 11 → 0 |
| Kubernetes docs | 86 | 100 | +14 | 6 → 0 |
| Red Hat docs | 85 | 99 | +14 | 0 → 0 |
| No slop | 83 | 96 | +13 | 10 → 0 |
| IBM Carbon | 83 | 96 | +12 | 4 → 0 |
| Stripe docs | 83 | 95 | +12 | 8 → 0 |
| Django docs | 86 | 97 | +11 | 2 → 0 |
| GOV.UK | 87 | 98 | +11 | 7 → 0 |
| Microsoft | 86 | 97 | +11 | 1 → 0 |
| 18F | 86 | 96 | +10 | 5 → 0 |
| Atlassian | 88 | 98 | +10 | 2 → 0 |
| GitLab docs | 84 | 94 | +10 | 8 → 0 |
| Intuit | 76 | 86 | +10 | 4 → 0 |
| Elastic docs | 89 | 98 | +9 | 6 → 0 |
| Mailchimp | 88 | 97 | +9 | 0 → 0 |
| Grafana docs | 89 | 96 | +7 | 0 → 0 |
| Adobe Spectrum | 83 | 89 | +6 | 0 → 0 |
| Monzo | 90 | 96 | +6 | 0 → 0 |
| NHS | 93 | 98 | +5 | 0 → 0 |
| Godot docs | 95 | 99 | +4 | 4 → 0 |
| Vue docs | 97 | 100 | +3 | 2 → 0 |
| Canada.ca | 88 | 89 | +1 | 0 → 0 |
| GitHub Docs | 97 | 98 | +1 | 2 → 0 |
| Homebrew | 99 | 100 | +1 | 0 → 0 |
| Python docs | 99 | 100 | +1 | 0 → 0 |
| Australian Government | 81 | 78 | -3 | 0 → 0 |
| MDN Web Docs | 90 | 87 | -3 | 0 → 0 |
| Ubuntu docs | 81 | 75 | -6 | 0 → 0 |

</details>

Differences of a few points don't mean much, because the samples are small:

- Every voice shares the same 8 baseline samples from October 28, 2026.
- The model wrote the samples for five voices on that day, and for the other 30 on December 22, 2026.
- A second baseline from December 22 scored 1.5 points lower on average, and up to 8 points lower for a single voice.
- Voices with few measurable rules, such as Ubuntu and Intuit, vary the most.

For every number, see the [full report](results/results.md) and the
[raw outputs](results/generations.jsonl).

## How the checker decides

The checker flags a phrase only when models use it far more often than people
do. To find those phrases, I counted 67 tells in 6,275 words of model output.
Then I counted them in 103,666 words of READMEs and release notes that people
wrote before ChatGPT existed.

Your grade depends on how many tells the text has per 100 words. This table
shows how the 135 human documents and 40 model samples graded:

| Grade | Human documents, before 2022 | Model samples |
|---|---:|---:|
| A | 67 | 8 |
| B | 35 | 1 |
| C | 20 | 7 |
| D | 12 | 7 |
| F | 1 | 17 |

The [evidence](evidence/EVIDENCE.md) lists every count. It includes the 13
phrases that I left out because people use them too.

## Know the limits

- All model samples come from one local model, `gemma-4-12b`, and other models have other habits. If you can run a different model, [add your samples](CONTRIBUTING.md).
- A good grade means that the text avoids known tells. It doesn't prove that a person wrote it, and a person can still get a D.
- The benchmark checks whether the model followed the file. It doesn't check whether a reader would mistake the text for the real brand.

## Contribute

<img src="assets/quill.svg" align="right" width="150" alt="Quill the parrot waving a wing">

You can add a voice or send samples from another model. Before you start, read
the [contributing guide](CONTRIBUTING.md), the [template](TEMPLATE.md), and the
[format](FORMAT.md).

Each voice needs a published guide or public pages as its source. Cite every
source, paraphrase instead of copying, and make sure that `python score/voicescore.py selftest` passes.
This repository doesn't accept voices of individual people.

The parrot is Quill. People call language models parrots because they repeat
what they've read, and Quill is the one that checks the draft first.

## Disclaimer

The voice files are unofficial. They describe public writing styles and aren't
affiliated with or endorsed by GDS, Mailchimp, Intuit, Google, Microsoft,
Stripe, Shopify, GitLab, Atlassian, Red Hat, Apple, GitHub, Monzo, the NHS,
Adobe, the Wikimedia Foundation, Mozilla, the Linux Foundation, Docker,
Canonical, Elastic, Grafana Labs, the Python Software Foundation, the Django
Software Foundation, the U.S. General Services Administration, Guardian News &
Media, the BBC, the Australian Government, the Government of Canada, IBM, or the
Godot, Homebrew, PostgreSQL and Vue projects. All trademarks belong to their
owners.

## License

The voices and the format (`voices/`, `FORMAT.md`, `TEMPLATE.md`) use
[CC BY 4.0](LICENSE-CONTENT). The code and the assets use the [MIT license](LICENSE).
