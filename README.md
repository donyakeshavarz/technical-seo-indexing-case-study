# Investigating Persistent Indexing Issues on Accessible Service Pages

**A longitudinal technical SEO case study**

Donya Keshavarz · Research in progress · v0.1.0 (initial research edition)

> **Interim result:** Three of seven monitored URLs were reported indexed at the final checkpoint. The primary indexing problem remains unresolved, and no definitive root cause has been established.

## Research overview

Why can technically accessible landing pages remain outside Google's index? This case study examines persistent indexing issues on a custom-built, server-rendered PHP-based website through repeated URL Inspection observations, accessibility checks, canonical and redirect analysis, sitemap diagnostics, and analysis of available crawler evidence.

The documented investigation identified real technical defects, recorded remediation work, and revealed different indexing trajectories within the same website. It distinguishes observed outcomes from causal explanations instead of presenting an unfinished investigation as a success story.

## Research at a glance

| Metric | Recorded result |
| --- | ---: |
| Elapsed monitoring period | 146 days |
| Distinct monitoring checkpoints | 34 |
| Observation rows | 35 |
| URLs tracked by the final checkpoint | 7 |
| Reported indexed at the final checkpoint | 3 / 7 (42.9%) |
| Indexed original child pages | 1 / 4 (25%) |
| Confirmed root cause | Not established |

The percentages describe only the monitored cohort. One page was added later; these are not site-wide indexing rates.

![Categorical heatmap of 35 observation rows across seven coded URLs](figures/indexing-status-heatmap.png)

## Interim findings

- Historical inconsistencies involving canonical preferences, legacy URLs, and redirects were identified and addressed.
- Intermittent sitemap HTTP failures were documented; all three sampled sitemap endpoints returned HTTP 200 in immediate post-refactor checks, with response times of 136–215 ms.
- Reviewing log coverage and crawler identity changed the interpretation of apparent Googlebot activity.
- One original child transitioned from a recorded crawled-but-not-indexed state to indexed and remained indexed in subsequent recorded snapshots.
- Three original child pages remained unresolved, without a recorded crawled-but-not-indexed or indexed state in the available monitoring series.
- A later-added page retained a historical 404 in its stored inspection report despite a successful live test.

None of these observations independently establishes which intervention caused an indexing outcome.

## Explore the research

| Resource | Purpose |
| --- | --- |
| [Full case study](CASE-STUDY.md) | Research background, investigation, outcomes and limitations |
| [Research methodology](docs/research-methodology.md) | Evidence model, diagnostic workflow and interpretation |
| [Research timeline](docs/research-timeline.md) | Selected milestones using relative time |
| [Hypothesis register](docs/hypothesis-register.md) | Evidence, open questions and next discriminating tests |
| [Indexing history CSV](data/indexing-history.csv) | De-identified longitudinal observations |
| [Sitemap checks CSV](data/sitemap-checks.csv) | Anonymized post-refactor response measurements |
| [Dataset documentation](data/README.md) | Field definitions, status codes and data qualifications |
| [Evidence inventory](evidence/README.md) | Available evidence and public-disclosure limitations |
| [Changelog](CHANGELOG.md) | Research edition history |

## Research integrity and confidentiality

The website identity, actual URLs, calendar dates, raw logs, operational configuration and commercial targeting details are withheld. The public dataset uses stable coded page identifiers and relative monitoring days. This approach limits direct disclosure but does not guarantee that the site cannot be inferred from the author's professional affiliations or the published research pattern.

This edition is derived from the author's historical research records. It does not claim independent re-execution of historical tests or external peer review. Figures are derived visualizations, not original Search Console screenshots.

No ranking, traffic, conversion or business-performance improvement is asserted. The research remains in progress.

**Author:** Donya Keshavarz
