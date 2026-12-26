# Research methodology

## Design and scope

This is a longitudinal observational investigation on a single custom-built, server-rendered PHP-based website. It follows a fixed set of original landing pages and a later addition. A parent hub and related landing page provide comparisons with the original child pages. The cohort is purposefully selected because of the indexing issue, rather than representing a site-wide random sample.

## Diagnostic workflow

```mermaid
flowchart TD
    A[Observe reported indexing problem] --> B[Define research question]
    B --> C[Form plausible hypotheses]
    C --> D[Conduct technical checks]
    D --> E[Assess evidence and limitations]
    E --> F[Record intervention or observation]
    F --> G[Monitor subsequent checkpoints]
    G --> A
```

The loop represents the working research process, not a claim of an experimentally controlled intervention sequence.

## Evidence model

| Evidence type | Question addressed | Interpretation limit |
| --- | --- | --- |
| Stored URL Inspection | What status is reported for a URL? | Historical report, not necessarily current live status |
| Live URL Inspection | Can the tested URL be fetched and parsed in this diagnostic context? | Does not guarantee ordinary Search crawling, canonical selection or index inclusion |
| HTTP and HTML checks | Is the sampled public response technically consistent? | Not continuous monitoring or exhaustive validation |
| Sitemap output and reports | Are intended URLs listed and sitemap retrieval reported as successful? | Does not establish every listed URL was crawled or indexed |
| Available access-record analysis | Are relevant crawler requests identifiable within the sample? | Requires coverage and source authentication; missing requests do not prove absence |
| Implementation records | Which engineering or SEO interventions were recorded? | Temporal proximity does not imply causation |
| Within-site comparison | Do recorded page trajectories differ? | Pages are not experimentally equivalent |
| External official references | What are the documented limits of the diagnostic tools? | General guidance, not evidence of the site's specific causal mechanism |

## Historical technical checks

The recorded audit covered HTTP responses, redirect consistency, declared canonicals, robots and indexing directives, source HTML, direct navigation links, sitemap output and live inspections. The audit checked sampled responses and identified specific historical inconsistencies. Broader or future technical conditions were not assumed to be identical.

## Crawler evidence protocol

The investigation learned that the initial records did not capture a known successful diagnostic request. Log coverage was therefore evaluated before treating absence of a request as meaningful, and more relevant request records were reviewed. Normal Search crawler evidence, diagnostic tool fetches and unverified User-Agent matches were interpreted separately.

For future independent checks, establish the relevant log coverage and use the source-verification procedures documented by [Google](https://developers.google.com/crawling/docs/crawlers-fetchers/verify-google-requests). Preserve enough private evidence to support a classification, without publishing raw request identifiers. A classification that cannot be authenticated should remain unconfirmed. Historical verification records and available archive coverage are incomplete here.

## Monitoring and data transformation

Exploratory monitoring began on 31 May 2026. During that phase, Google search-result observations were used to detect possible indexing problems; precise URL Inspection categories were not recorded. The focused diagnostic series began on 2 August 2026, which remains structured day 0, 63 days after the start of exploratory monitoring. The overall research interval spans 209 elapsed days; the underlying structured monitoring table contains 34 distinct monitoring dates from its baseline to cutoff, spanning 146 elapsed days. The exploratory register extends into the structured period, and observations with overlapping dates are not duplicate evidence of equivalent status. The public dataset replaces addresses with P01–P07 and dates with relative elapsed days and checkpoint IDs. It preserves every recorded row, including a same-checkpoint later observation for P02. Missing values are explicit NA, not Unknown or unindexed.

No new inspection observations were created. First observed events refer to the monitoring snapshots; exact search-engine transition times are not known. See [Dataset documentation](../data/README.md).

## Exploratory monitoring and supplementary historical comparison

The broader manually maintained exploratory register was inspected separately from the structured P01–P07 dataset. The author used `De index` to mean that a URL was not observed in Google search results. Treat this as an exploratory search-visibility observation, not confirmed removal from the index or a specific URL Inspection category. The original labels may be retained in private evidence but no early search-result status is converted to a detailed diagnostic code. [Google Search Central](https://developers.google.com/search/docs/monitor-debug/search-operators) explains why search-result checks and search operators are limited for index diagnostics. Only explicitly dated columns were considered; entries without dates, missing statuses, and undefined labels are not treated as established exclusion or indexing. A recorded request is an action, not a confirmed crawl or completed index transition. Source and destination URLs may refer to the same underlying content, so they are not independent experimental units. No supplemental row-level records, URL mapping, individual observation dates or exact aggregate breakdowns are included.

The observed ordering of migration-related status records is analyzed as a retrospective within-site comparison, with the migration history supplied by the author. The author's report of current indexing performance outside the affected group is treated separately from the historical register; no contemporary complete URL inventory or latency measurements were supplied to independently verify it. No causal effect or precise time to index can be estimated from discrete snapshots and uncontrolled overlapping changes.

## Proposed prospective path-group test

Where operationally appropriate, predefine a comparison between genuinely distinct, comparable new pages in the `/services/` path group and an alternative path group; do not create duplicate pages solely to force an indexing comparison. Record the baseline and intended outcomes before publication. Match or document page type, novelty, content quality, launch timing, template, direct HTML navigation and link depth, sitemap inclusion and metadata, HTTP response, directives, self-canonical declarations, redirect history, and indexing-request policy. Record ordinary crawling using verified and coverage-checked request evidence, separately from diagnostic fetches.

At identical observation intervals, record time from publication to first verified ordinary crawl and time to first observed index inclusion; distinguish missing evidence from confirmed events. For pages without an observed event by a predefined cutoff, report the observation as censored rather than claiming permanent exclusion. Track content or technical changes and acknowledge residual confounding. Do not deliberately migrate high-value production pages merely to test a word, and do not infer a literal-label effect from a single path-group comparison.

This proposed design has not been executed; it introduces no new primary monitoring observations.

## Attribution and evaluation

Findings are classified as a documented historical defect, an observed status change, an intervention, an interpretive limitation or an unresolved hypothesis. An observed transition after an intervention does not by itself show that the intervention caused the transition.

Content, site maintenance, linking and technical changes overlapped with monitoring, limiting control of variables. Within-site comparisons can weaken a broad hypothesis, but cannot establish a precise success factor without comparable conditions and independent evidence.

The public package provides the coded data and derived figures, not independently replicated historical tests or peer-reviewed conclusions.
