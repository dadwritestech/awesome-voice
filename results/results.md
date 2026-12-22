Model: `gemma-4-12b`. 8 baseline sample(s); each voice scored on the same prompts with its VOICE.md in the system prompt.

| Voice | Fit without VOICE.md | Fit with VOICE.md | Change | Banned-phrase hits (without → with) | Mean sentence words (without → with) | Target | Embedding: closer to After examples (without → with) |
|---|---:|---:|---:|---|---|---|---|
| 18F | 86 | 96 | +10 | 5 → 0 | 11.0 → 10.3 | 8-20 | -0.011 → +0.033 |
| Adobe Spectrum | 83 | 89 | +6 | 0 → 0 | 11.0 → 9.4 | 8-20 | +0.006 → +0.023 |
| Apple | 71 | 98 | +27 | 4 → 0 | 11.0 → 12.1 |  | -0.025 → -0.027 |
| Atlassian | 88 | 98 | +10 | 2 → 0 | 11.0 → 11.0 | 6-18 | +0.005 → +0.025 |
| Australian Government | 81 | 78 | -3 | 0 → 0 | 11.0 → 9.7 | 12-18 | +0.008 → +0.018 |
| BBC News | 75 | 100 | +25 | 0 → 0 | 11.0 → 12.6 |  | +0.004 → +0.006 |
| Canada.ca | 88 | 89 | +1 | 0 → 0 | 11.0 → 8.4 | 8-15 | -0.012 → +0.005 |
| Django docs | 86 | 97 | +11 | 2 → 0 | 11.0 → 13.1 |  | -0.060 → -0.034 |
| Docker docs | 77 | 99 | +22 | 4 → 0 | 11.0 → 10.8 |  | -0.005 → +0.002 |
| Elastic docs | 89 | 98 | +9 | 6 → 0 | 11.0 → 10.9 | 8-20 | -0.043 → -0.030 |
| GitHub Docs | 97 | 98 | +1 | 2 → 0 | 11.0 → 9.0 | 8-20 | -0.005 → -0.005 |
| GitLab docs | 84 | 94 | +10 | 8 → 0 | 11.0 → 10.3 | 8-20 | -0.007 → +0.003 |
| Godot docs | 95 | 99 | +4 | 4 → 0 | 11.0 → 8.7 | 8-20 | -0.006 → +0.010 |
| Google developer documentation | 82 | 96 | +14 | 11 → 0 | 11.0 → 10.4 | 10-22 | -0.039 → -0.022 |
| GOV.UK | 87 | 98 | +11 | 7 → 0 | 11.0 → 8.7 | 8-18 | -0.038 → +0.001 |
| Grafana docs | 89 | 96 | +7 | 0 → 0 | 11.0 → 8.6 | 8-20 | -0.012 → -0.009 |
| The Guardian | 81 | 100 | +19 | 0 → 0 | 11.0 → 14.6 |  | -0.019 → -0.009 |
| Homebrew | 99 | 100 | +1 | 0 → 0 | 11.0 → 9.7 | 8-20 | +0.024 → +0.027 |
| IBM Carbon | 83 | 96 | +12 | 4 → 0 | 11.0 → 11.1 | 8-20 | -0.026 → -0.004 |
| Intuit | 76 | 86 | +10 | 4 → 0 | 11.0 → 10.7 |  | -0.013 → +0.006 |
| Kubernetes docs | 86 | 100 | +14 | 6 → 0 | 11.0 → 10.1 |  | -0.052 → -0.035 |
| Mailchimp | 88 | 97 | +9 | 0 → 0 | 11.0 → 10.6 | 8-18 | -0.013 → +0.005 |
| MDN Web Docs | 90 | 87 | -3 | 0 → 0 | 11.0 → 10.0 | 8-20 | -0.014 → -0.004 |
| Microsoft | 86 | 97 | +11 | 1 → 0 | 11.0 → 8.3 | 6-16 | -0.004 → +0.021 |
| Monzo | 90 | 96 | +6 | 0 → 0 | 11.0 → 10.4 | 8-20 | -0.016 → +0.013 |
| NHS | 93 | 98 | +5 | 0 → 0 | 11.0 → 9.3 | 8-20 | -0.017 → -0.021 |
| No slop | 83 | 96 | +13 | 10 → 0 | 11.0 → 11.1 | 8-20 | -0.012 → +0.018 |
| PostgreSQL | 81 | 100 | +19 | 2 → 0 | 11.0 → 12.3 | 8-20 | +0.009 → +0.024 |
| Python docs | 99 | 100 | +1 | 0 → 0 | 11.0 → 10.5 | 8-20 | -0.024 → -0.003 |
| Red Hat docs | 85 | 99 | +14 | 0 → 0 | 11.0 → 9.4 | 10-22 | -0.040 → -0.001 |
| Shopify Polaris | 81 | 97 | +16 | 8 → 1 | 11.0 → 9.3 | 5-14 | -0.045 → -0.008 |
| Stripe docs | 83 | 95 | +12 | 8 → 0 | 11.0 → 10.4 | 10-22 | -0.001 → +0.047 |
| Ubuntu docs | 81 | 75 | -6 | 0 → 0 | 11.0 → 12.8 |  | -0.009 → -0.003 |
| Vue docs | 97 | 100 | +3 | 2 → 0 | 11.0 → 10.2 | 8-20 | -0.021 → -0.026 |
| Wikipedia | 82 | 100 | +18 | 0 → 0 | 11.0 → 12.1 | 8-20 | +0.026 → +0.023 |

Per-target scores (0-1, without → with):

| Voice | sentence_length | long_sentences | paragraph_length | contractions | passive_voice | exclamations | second_person | banned_phrases |
|---|---|---|---|---|---|---|---|---|
| 18f | 0.97 → 0.99 | 1.00 → 1.00 | n/a | 0.57 → 0.84 | n/a | n/a | n/a | 0.84 → 1.00 |
| adobe | 0.97 → 0.99 | 1.00 → 1.00 | n/a | 0.57 → 0.00 | n/a | 0.62 → 1.00 | 0.78 → 0.88 | 1.00 → 1.00 |
| apple | n/a | n/a | n/a | 0.57 → 0.94 | n/a | 0.62 → 1.00 | n/a | 0.88 → 1.00 |
| atlassian | 1.00 → 1.00 | 0.99 → 1.00 | 1.00 → 1.00 | 0.57 → 1.00 | 0.96 → 0.98 | 0.75 → 1.00 | 0.78 → 0.88 | 0.94 → 1.00 |
| australian-government | 0.89 → 0.81 | 0.96 → 1.00 | n/a | 0.57 → 0.12 | n/a | 0.62 → 1.00 | 0.78 → 0.77 | 1.00 → 1.00 |
| bbc-news | n/a | n/a | n/a | 0.43 → 1.00 | n/a | n/a | n/a | 1.00 → 1.00 |
| canada-ca | 0.97 → 0.98 | 0.89 → 1.00 | 1.00 → 1.00 | 0.57 → 0.47 | n/a | n/a | 0.78 → 0.75 | 1.00 → 1.00 |
| django | n/a | n/a | n/a | n/a | n/a | n/a | 0.78 → 0.94 | 0.94 → 1.00 |
| docker | n/a | n/a | n/a | n/a | n/a | 0.62 → 1.00 | 0.78 → 0.96 | 0.88 → 1.00 |
| elastic | 0.97 → 1.00 | 1.00 → 1.00 | n/a | n/a | n/a | n/a | 0.78 → 0.93 | 0.81 → 1.00 |
| github-docs | 0.97 → 0.94 | 1.00 → 1.00 | n/a | n/a | n/a | n/a | n/a | 0.94 → 1.00 |
| gitlab-docs | 0.97 → 1.00 | 1.00 → 1.00 | 1.00 → 1.00 | 0.57 → 0.00 | 0.96 → 1.00 | 0.62 → 1.00 | 0.78 → 0.99 | 0.75 → 1.00 |
| godot | 0.97 → 0.97 | 1.00 → 1.00 | n/a | n/a | n/a | n/a | n/a | 0.88 → 1.00 |
| google-developer | 0.93 → 0.92 | 1.00 → 1.00 | 1.00 → 1.00 | 0.57 → 0.82 | 0.93 → 1.00 | 0.62 → 1.00 | 0.78 → 0.92 | 0.66 → 1.00 |
| gov-uk | 0.97 → 0.97 | 0.96 → 1.00 | 1.00 → 1.00 | 1.00 → 1.00 | 0.93 → 1.00 | 0.62 → 1.00 | 0.78 → 0.86 | 0.78 → 1.00 |
| grafana | 0.97 → 0.95 | 0.96 → 1.00 | 1.00 → 0.88 | 0.57 → 1.00 | n/a | n/a | 0.78 → 0.91 | 1.00 → 1.00 |
| guardian | n/a | n/a | n/a | n/a | n/a | 0.62 → 1.00 | n/a | 1.00 → 1.00 |
| homebrew | 0.97 → 1.00 | 1.00 → 1.00 | n/a | n/a | n/a | n/a | n/a | 1.00 → 1.00 |
| ibm-carbon | 0.97 → 1.00 | 1.00 → 1.00 | n/a | 0.57 → 0.83 | n/a | 0.75 → 1.00 | 0.78 → 0.88 | 0.88 → 1.00 |
| intuit | n/a | n/a | n/a | 0.57 → 0.58 | n/a | n/a | 0.78 → 0.94 | 0.88 → 1.00 |
| kubernetes | n/a | n/a | 1.00 → 1.00 | n/a | n/a | n/a | 0.78 → 1.00 | 0.81 → 1.00 |
| mailchimp | 0.97 → 1.00 | 1.00 → 1.00 | 1.00 → 1.00 | 0.57 → 0.93 | 0.93 → 1.00 | 0.75 → 1.00 | 0.78 → 0.83 | 1.00 → 1.00 |
| mdn | 0.97 → 1.00 | 1.00 → 1.00 | n/a | 0.57 → 0.42 | n/a | n/a | n/a | 1.00 → 1.00 |
| microsoft | 1.00 → 1.00 | 0.96 → 1.00 | 1.00 → 1.00 | 0.57 → 0.86 | 0.93 → 1.00 | 0.62 → 1.00 | 0.78 → 0.86 | 0.97 → 1.00 |
| monzo | 0.97 → 1.00 | 1.00 → 1.00 | n/a | 0.57 → 0.82 | n/a | n/a | n/a | 1.00 → 1.00 |
| nhs | 0.97 → 0.98 | 0.89 → 1.00 | 1.00 → 1.00 | 1.00 → 1.00 | n/a | n/a | 0.78 → 0.92 | 1.00 → 1.00 |
| no-slop | 0.97 → 1.00 | 1.00 → 1.00 | 1.00 → 1.00 | 0.57 → 0.67 | 0.96 → 1.00 | 0.62 → 1.00 | 0.78 → 0.92 | 0.69 → 1.00 |
| postgresql | 0.97 → 1.00 | 1.00 → 1.00 | n/a | n/a | n/a | 0.62 → 1.00 | n/a | 0.94 → 1.00 |
| python-docs | 0.97 → 1.00 | 1.00 → 1.00 | n/a | n/a | n/a | n/a | n/a | 1.00 → 1.00 |
| red-hat | 0.93 → 0.92 | 1.00 → 1.00 | 1.00 → 1.00 | n/a | 0.98 → 1.00 | 0.62 → 1.00 | 0.78 → 0.99 | 1.00 → 1.00 |
| shopify-polaris | 1.00 → 1.00 | 0.95 → 1.00 | 0.88 → 0.88 | n/a | 0.93 → 0.96 | 0.62 → 1.00 | 0.78 → 0.97 | 0.75 → 0.97 |
| stripe-docs | 0.93 → 0.97 | 1.00 → 1.00 | 1.00 → 1.00 | 0.57 → 0.75 | 0.96 → 1.00 | 0.62 → 1.00 | 0.78 → 0.91 | 0.75 → 1.00 |
| ubuntu | n/a | n/a | n/a | 0.57 → 0.00 | n/a | n/a | n/a | 1.00 → 1.00 |
| vue | 0.97 → 1.00 | 1.00 → 1.00 | n/a | n/a | n/a | n/a | n/a | 0.94 → 1.00 |
| wikipedia | 0.97 → 1.00 | 1.00 → 1.00 | n/a | n/a | n/a | 0.62 → 1.00 | n/a | 1.00 → 1.00 |

Generic AI-tell phrases in baseline output: 53 across 8 sample(s).
- with 18F: 11 across 8 sample(s)
- with Adobe Spectrum: 4 across 8 sample(s)
- with Apple: 6 across 8 sample(s)
- with Atlassian: 9 across 8 sample(s)
- with Australian Government: 4 across 8 sample(s)
- with BBC News: 10 across 8 sample(s)
- with Canada.ca: 3 across 8 sample(s)
- with Django docs: 9 across 8 sample(s)
- with Docker docs: 3 across 8 sample(s)
- with Elastic docs: 9 across 8 sample(s)
- with GitHub Docs: 2 across 8 sample(s)
- with GitLab docs: 2 across 8 sample(s)
- with Godot docs: 1 across 8 sample(s)
- with Google developer documentation: 6 across 8 sample(s)
- with GOV.UK: 3 across 8 sample(s)
- with Grafana docs: 5 across 8 sample(s)
- with The Guardian: 9 across 8 sample(s)
- with Homebrew: 5 across 8 sample(s)
- with IBM Carbon: 6 across 8 sample(s)
- with Intuit: 7 across 8 sample(s)
- with Kubernetes docs: 2 across 8 sample(s)
- with Mailchimp: 5 across 8 sample(s)
- with MDN Web Docs: 8 across 8 sample(s)
- with Microsoft: 6 across 8 sample(s)
- with Monzo: 7 across 8 sample(s)
- with NHS: 2 across 8 sample(s)
- with No slop: 0 across 8 sample(s)
- with PostgreSQL: 5 across 8 sample(s)
- with Python docs: 4 across 8 sample(s)
- with Red Hat docs: 1 across 8 sample(s)
- with Shopify Polaris: 3 across 8 sample(s)
- with Stripe docs: 10 across 8 sample(s)
- with Ubuntu docs: 7 across 8 sample(s)
- with Vue docs: 5 across 8 sample(s)
- with Wikipedia: 4 across 8 sample(s)
