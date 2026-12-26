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

The underlying monitoring table contains 34 distinct monitoring dates from baseline to cutoff, spanning 146 elapsed days. The public dataset replaces addresses with P01–P07 and dates with relative elapsed days and checkpoint IDs. It preserves every recorded row, including a same-checkpoint later observation for P02. Missing values are explicit NA, not Unknown or unindexed.

No new inspection observations were created. First observed events refer to the monitoring snapshots; exact search-engine transition times are not known. See [Dataset documentation](../data/README.md).

## Attribution and evaluation

Findings are classified as a documented historical defect, an observed status change, an intervention, an interpretive limitation or an unresolved hypothesis. An observed transition after an intervention does not by itself show that the intervention caused the transition.

Content, site maintenance, linking and technical changes overlapped with monitoring, limiting control of variables. Within-site comparisons can weaken a broad hypothesis, but cannot establish a precise success factor without comparable conditions and independent evidence.

The public package provides the coded data and derived figures, not independently replicated historical tests or peer-reviewed conclusions.
