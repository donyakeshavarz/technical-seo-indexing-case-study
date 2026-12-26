# Dataset documentation

This directory contains the de-identified monitoring record and three historical sitemap response measurements. No real page addresses, domain names, individual observation dates within the data files, raw logs or private configuration are present.

## Indexing history

The overall study began on 31 May 2026; the exploratory register recorded search-result visibility rather than precise URL Inspection categories and is not included in this dataset. The structured diagnostic period began on 2 August 2026 (day 0) and spans 146 elapsed days within the overall 209-day research interval. The exploratory `De index` label means not observed in search results; it does not correspond to a structured diagnostic code.

[indexing-history.csv](indexing-history.csv) is a wide-format UTF-8 CSV. One row is a recorded observation, not necessarily a fresh inspection of every cell.

| Field | Definition |
| --- | --- |
| observation_id | Unique ordered row identifier, O01–O35 |
| checkpoint_id | Unique monitoring-date identifier, C01–C34 |
| elapsed_day | Elapsed calendar days from structured monitoring baseline (day 0 = 2 August 2026); individual dates omitted from CSV |
| within_checkpoint | initial = baseline record for that checkpoint; later = additional same-checkpoint update |
| P01–P07 | Recorded stored inspection category for each coded URL |

### Category dictionary

| Code | Meaning |
| --- | --- |
| 0 | URL is unknown to Google |
| 1 | Discovered – currently not indexed |
| 2 | Crawled – currently not indexed |
| 3 | Indexed, according to stored URL Inspection |
| 4 | Not found (404), according to stored URL Inspection |
| X | Duplicate, Google chose a different canonical than the user |
| NA | No recorded value; not part of the available observation for that URL |

Codes are categorical. Do not average them, calculate their sum as a score, or interpret them as a mandatory linear progression. An Unknown state does not prove absence of crawling; a stored 404 does not prove a current HTTP 404.

### Cohort and data qualifications

- P01 is the parent hub; P02–P05 are the original child URLs; P06 is a related landing page; P07 is a child added later.
- The final cohort is seven URLs. The original child cohort is four. Including the later-added child, there are five child URLs at the final checkpoint.
- P06 at O01 is a historical recorded duplicate-canonical value, not proof of a dedicated day-0 inspection.
- P07's pre-observation cells are NA. Missing data must not be counted as a negative result.
- C31 (day 135) contains O31 and O32. Only P02's later recorded state changes (1 to 0). Other values in O32 are carried forward; this is not an additional whole-cohort reinspection.
- The series preserves historically corrected records from the underlying research table; it is not an export directly from Search Console.
- First observed states are not verified exact transition times. The final snapshot is an observation, not a promise of the current live status.

### Consistency checks

| Check | Result |
| --- | --- |
| Observation rows | 35 |
| Distinct checkpoint IDs | 34 |
| Elapsed days (last minus first) | 146 |
| Final monitored IDs | 7 |
| Last row | P01=3, P02=0, P03=1, P04=0, P05=3, P06=3, P07=4 |
| Indexed at final checkpoint | 3/7 (42.9%) |
| Indexed original children | 1/4 (25%) |
| Indexed children including later addition | 1/5 (20%) |

The [heatmap](../figures/indexing-status-heatmap.png) uses the same values and row order. Its equally spaced columns are ordered observations, not a continuous time scale. Day 135a and 135b distinguish the same-checkpoint records. Dashes in the figure represent NA.

## Sitemap checks

[sitemap-checks.csv](sitemap-checks.csv) contains three anonymized immediate post-refactor response measurements, converted exactly from recorded seconds to milliseconds.

| Field | Definition |
| --- | --- |
| endpoint_id | Stable public pseudonym, S01–S03; actual endpoints withheld |
| check_type | Immediate post-refactor historical check |
| http_status | Recorded HTTP response status |
| response_time_ms | Recorded response time in milliseconds |

Values: 178, 215 and 136 ms; all three recorded HTTP 200. The three observations do not establish sustained uptime, a distribution of latency, or a quantified pre/post speed improvement. No comparable numerical pre-refactor timing baseline is provided.

## Confidentiality

The original page mapping, individual observation dates and unredacted artifacts are kept outside the public repository. The two research-phase start dates are disclosed for methodological context. These files allow readers to reproduce the reported summaries and visualizations, not to reproduce the website's historical operating conditions or independently verify every primary source.
