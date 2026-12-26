# Investigating Persistent Indexing Issues on Accessible Service Pages

## A longitudinal technical SEO case study

| Study detail | Value |
| --- | --- |
| Author | Donya Keshavarz |
| Design | Longitudinal observational case study |
| Technical context | Custom-built, server-rendered PHP-based website |
| Overall research period | 209 elapsed days; exploratory monitoring began 31 May 2026 |
| Structured monitoring baseline | 2 August 2026; structured relative day 0 |
| Final recorded checkpoint in this edition | Structured day 146; overall research day 209 |
| Structured monitoring record | 34 distinct checkpoints; 35 observation rows |
| Status | Research in progress |
| Confirmed root cause | Not established |
| Edition | v0.1.2 — expanded monitoring scope |

> This de-identified edition documents an unfinished technical investigation. Website identifiers, full page URLs, child slugs, other path names, calendar dates other than the two disclosed phase-start dates, raw logs, private operational details and commercial targeting are withheld. The parent path prefix `/services/` is the sole disclosed path name, for evaluating the stated hypothesis. It reports historical findings with their evidentiary limits, not a definitive explanation of Google's indexing decisions.

## Contents

- [Executive summary](#1-executive-summary)
- [Problem definition and study cohort](#2-problem-definition-and-study-cohort)
- [Research framework](#3-research-framework)
- [Investigation](#4-investigation)
- [Longitudinal indexing observations](#5-longitudinal-indexing-observations)
- [Comparative analysis](#6-comparative-analysis)
- [Hypotheses and findings](#7-hypotheses-and-findings)
- [Practical lessons](#8-practical-lessons)
- [Limitations](#9-limitations)
- [Next research questions](#10-next-research-questions)
- [Interim conclusion](#11-interim-conclusion)
- [References](#references)

## 1. Executive summary

Exploratory monitoring began on 31 May 2026, using Google search-result observations to identify whether there was a recurring indexing-related problem. Once the issue warranted a focused technical investigation, structured monitoring of specific URL Inspection statuses began on 2 August 2026. The overall documented research period spans 209 elapsed days; the detailed structured series spans 146 elapsed days. The study identified a persistent indexing problem affecting a group of commercial landing pages. Several URLs were accessible from navigation, appeared in reviewed sitemaps, returned successful responses in sampled technical checks, and passed live URL Inspection tests. Yet stored Google Search Console reports repeatedly indicated that some were unknown to Google or discovered but not currently indexed.

The investigation centered on a question that a successful HTTP response alone cannot resolve: were these URLs receiving insufficient normal Search crawling, or were they receiving crawl and processing activity that was not adequately captured by the available evidence, followed by canonical or indexing decisions?

Historical technical inconsistencies were documented in URL normalization, canonical preferences, redirects, and sitemap generation. Remediation work was recorded and indexing behavior monitored over time. The investigation also corrected an important methodological assumption: diagnostic fetches and User-Agent matches must not be treated as authenticated normal Search crawling, and incomplete log records cannot establish that an unobserved request never occurred.

By the final checkpoint, three of seven tracked URLs were reported indexed. One of the four original child URLs had moved through a reported crawled-but-not-indexed state before being reported indexed. The other three original child URLs remained unresolved. A later-added child URL retained a historical 404 report even though subsequent live testing succeeded.

| Outcome at day 146 | Result |
| --- | ---: |
| Total monitored URLs | 7 |
| Reported indexed, whole monitored cohort | 3 / 7 (42.9%) |
| Reported indexed, original child cohort | 1 / 4 (25%) |
| Reported indexed, children including later addition | 1 / 5 (20%) |
| Original children still unresolved | 3 |
| Later-added child with historical 404 | 1 |

The denominators reflect different research cohorts. None represents the indexing rate of the entire website. No single causal explanation has been demonstrated.

A review of the exploratory monitoring register and author-reported URL relocations motivates an additional hypothesis: the unresolved behavior may be associated with the `/services/` URL path group. This is a more focused research direction, not a confirmed cause. The supplemental record is not pooled with the primary cohort or used to change its denominators.

## 2. Problem definition and study cohort

### 2.1 Technical context

The website was a custom-built, server-rendered PHP-based system. Public URLs, shared presentation, canonical declarations and dynamically generated sitemaps were relevant to the investigation. Site-level infrastructure changed during the monitoring period; no precise deployment details or private configuration are reproduced here. The public edition describes architecture only to the extent necessary to interpret the technical SEO work.

The original investigation focused on a parent landing-page hub, four child pages, and one related landing page that had experienced canonical-selection issues. An additional child page was included later. The report uses the following unique identifiers throughout:

| ID | Broad study role | Final stored status |
| --- | --- | --- |
| P01 | Parent hub; canonical recovery | Indexed |
| P02 | Original child | Unknown |
| P03 | Original child | Discovered, currently not indexed |
| P04 | Original child | Unknown |
| P05 | Original child; indexed comparison | Indexed |
| P06 | Related landing page; canonical recovery | Indexed |
| P07 | Later-added child; historical unavailable response | Stored 404 |

The parent hub is in the `/services/` path group; the full URL mapping and child slugs are not included. The pages were not selected as a random or representative sample of all URLs. P05 is useful for comparison but is not an experimental control; the pages differ in their histories, content, and linking conditions. P07 presents a distinct historical availability scenario.

### 2.2 Initial symptom

The stored URL Inspection reports for several target pages showed Unknown or Discovered states, with incomplete crawl and referring information. A successful live test did not resolve the apparent contradiction. The report's stored state describes Google's available historical information; a live diagnostic fetch evaluates the current tested URL in a particular context. These are different forms of evidence.

A site's internal links and sitemap also establish potential discovery paths rather than proof that Google selected every listed URL for normal crawling or inclusion. The investigation therefore treated accessibility, discovery, normal crawling, canonical processing, and index inclusion as separate diagnostic questions.

### 2.3 Research questions

1. Are the target URLs technically accessible and eligible in sampled current checks?
2. Are public URL variants, redirects, declared canonicals and sitemap entries consistent?
3. Do access logs cover the relevant request types, and can verified normal Search crawling be identified separately from diagnostic fetches?
4. Can different recorded outcomes within the same website narrow the hypotheses?
5. What limitations prevent independent attribution of observed indexing changes to a particular remediation?
6. Is the observed difference in crawl and index outcomes associated with membership in the `/services/` path group, and can that association be distinguished from URL history, discovery signals, and other concurrent factors?

## 3. Research framework

The study followed an iterative evidence-led workflow: observe a problem, formulate a research question, develop a hypothesis, conduct a diagnostic check, assess the supporting evidence and its limits, record an intervention or decision, and monitor subsequent observations.

The detailed procedure and data conventions are provided in [Research methodology](docs/research-methodology.md). Historical evidence categories are listed in the [Evidence inventory](evidence/README.md).

Three levels of evidence are distinguished:

- **Primary observations:** recorded Search Console inspections, HTTP and HTML checks, sitemap output, summarized log-analysis results, and implementation records.
- **Comparative observations:** differences between URLs and page roles within the investigated website.
- **External references:** official Google documentation supporting the interpretation of diagnostic tools and search behavior. General documentation cannot establish the root cause of an individual site's indexing problem.

The research has two evidence phases. Exploratory monitoring began on 31 May 2026 using search-result checks, before the investigator began recording detailed URL Inspection categories. The manually maintained historical register uses explicitly dated observations and extends into the later period. On 2 August 2026, 63 elapsed days after the start of exploratory monitoring, the structured diagnostic baseline was established. The structured record contains 34 distinct checkpoints across 146 elapsed days and 35 observation rows because one URL has two recorded states at the same checkpoint. The overall research interval is 209 elapsed days; the structured-day axis is unchanged. Some dates overlap between the sources and must not be double-counted.

The exploratory label `De index` was used by the author when a URL was not observed in Google search results. It does not establish that the URL was previously indexed, was removed from the index, or had any particular URL Inspection status. A precise historical inspection category cannot be assigned retrospectively from search-result absence alone. Google documents the retrieval limitations of search-result checks [10].

The status codes are categorical rather than numerical stages. See the [dataset dictionary](data/README.md) for definitions, missing-value treatment and the qualifications attached to the intra-checkpoint observations.

## 4. Investigation

### 4.1 Initial accessibility audit

The first stage evaluated whether straightforward technical restrictions could explain the missing pages. The audit considered the applicable robots rules, page-level and header-based indexing directives, HTTP status, self-referencing canonical declarations, HTML content, internal links and live URL Inspection results.

| Diagnostic category | Historical observation | Evidentiary limit |
| --- | --- | --- |
| Robots and indexing directives | No relevant restriction was found in sampled checks | Historical or conditional restrictions are not exhaustively ruled out |
| HTTP accessibility | Sampled final target URLs returned successful responses | Does not establish continuous availability for every crawler |
| Canonical declarations | Correct self-referencing declarations were observed on sampled final URLs | Does not prove Google's selected canonical |
| Source HTML | Main content and links were present in sampled output | Does not establish every rendering or content-quality condition |
| Internal navigation | Direct HTML links and reachable landing pages were observed | Does not measure every linking signal or actual crawler selection |
| Live URL Inspection | Successful diagnostic fetches with crawl and indexing allowed | Does not prove an ordinary crawl or index inclusion |

These checks weakened simple explanations such as a persistent page-level indexing prohibition in the tested contexts. They did not demonstrate that every search-related request had succeeded or that the unresolved pages had been normally crawled.

### 4.2 URL migration and canonical consistency

The investigation then identified historical parallel URL variants, including equivalent variants that returned successful responses despite the intended preference for a single public URL. Conflicting URL variants also appeared in generated sitemap output.

An earlier stored inspection for P01 showed a discrepancy between the declared canonical and Google's selected canonical. Routing and sitemap alignment work was undertaken to bring the intended public URL, redirects, canonical declarations and links into agreement. Legacy and redirected entries were also reviewed and removed from sitemap output where appropriate.

Google describes redirects and canonical declarations as strong canonical signals and sitemap inclusion as a weaker signal [3]. Their consistency matters, but none can force Google to select a particular URL.

The P01 and P06 monitoring histories later showed recovery from the recorded duplicate-canonical category. The available chronology includes several overlapping changes, so it cannot establish that any particular correction independently caused their recovery.

### 4.3 Page differentiation and the monitoring baseline

At the baseline, the parent hub and four original child pages received a substantive content and presentation redesign. The intended purpose was to distinguish page roles and their search purpose. Manual indexing requests were recorded after the update.

The project considered potential similarity between page templates, content sections and the parent-child information architecture. This was a qualitative audit, not a quantified semantic-similarity experiment or proof of a search-engine quality decision.

The team continued ordinary content and internal-link work during the study. As a result, the monitoring period does not constitute a controlled no-change experiment. Multiple improvements can be justified for a functioning website even though simultaneous interventions make independent research attribution more difficult.

### 4.4 Log coverage and crawler identity

A critical correction to the early diagnostic approach emerged when an initial set of access records did not capture a known successful diagnostic fetch. This established that the available record could miss a request known to have occurred. Consequently, an absent entry in that sample could not support a reliable claim that a normal crawler never accessed the page.

The investigation examined more relevant HTTPS records and separated normal Search crawler evidence from Google Inspection Tool requests and unverified Googlebot-like User-Agents. Google provides source verification methods for authenticating crawler requests [4]; a User-Agent string alone is not authentication.

For the reviewed samples, successful diagnostic fetches were present for target pages, but a direct normal Search crawl could not be confirmed for the original child URLs within the initial analyzed windows after excluding unsuitable matches. Other parts of the website showed crawler-related activity. The later reviewed sample also did not independently confirm normal Search requests for the final child URLs.

These are limited statements about reviewed evidence, not assertions that the pages had never been crawled. Some historical log archives were unavailable, and the full contemporaneous verification record is not reproduced in this edition. In particular, a stored report for P05 described normal Search crawling outside one later available log window, illustrating why a negative result within that window is compatible with earlier crawling and index inclusion.

The investigation thus prioritized better classification and observation coverage. Distinguishing a known diagnostic fetch from an ordinary crawl can materially change how an indexing problem is interpreted.

### 4.5 Sitemap reliability and engineering remediation

The historical log analysis also documented intermittent HTTP 500 responses on a sitemap endpoint. The generation approach was revised to reduce avoidable runtime dependencies and improve reliability. The precise implementation, configuration and real endpoint addresses are not part of the public edition.

Immediate post-refactor tests recorded the following results:

| Anonymized endpoint | HTTP status | Response time |
| --- | ---: | ---: |
| S01 | 200 | 178 ms |
| S02 | 200 | 215 ms |
| S03 | 200 | 136 ms |

All three tests returned successful HTTP responses. Their observed response-time range was 136–215 ms. These are individual historical measurements, not a repeated latency benchmark or an uptime estimate. Comparable pre-refactor timings are not available in this publication, so no percentage speed improvement is asserted.

The public URL mapping and target coverage were also reviewed. A later supplied sitemap output contained the monitored service-cluster URLs, and a later Search Console sitemap checkpoint reported successful processing. These observations weaken the hypothesis of a persistent missing-target or persistent sitemap-failure explanation at those checkpoints; intermittent or historical problems remain possible.

Sitemap coverage can assist URL discovery, but Google explicitly distinguishes that from a guarantee of crawling or indexing [2]. The recorded correction is evidence of engineering work, not a demonstrated causal indexing result. The source values are available in [sitemap-checks.csv](data/sitemap-checks.csv).

### 4.6 Divergent indexing outcomes

The monitoring series recorded P01 as indexed from day 7 onward and P06 as indexed from day 24 onward. P05, one of the original unresolved children, was first recorded as Crawled, currently not indexed on day 50 and again at the next recorded checkpoint. At day 64 it was first recorded as Indexed.

P05 remained in the indexed category at every subsequent recorded checkpoint through day 146: an observation interval of 82 elapsed days. This describes the recorded snapshots, not proof of uninterrupted inclusion between inspections.

In contrast, P02, P03 and P04 remained in Unknown or Discovered categories throughout the recorded series. None was observed in a Crawled, currently not indexed or Indexed state. The absence of those report categories is not proof that no normal crawl took place.

P05 weakens an explanation based on a blanket indexing prohibition affecting the entire landing-page section. It does not identify the independent cause of its different trajectory. Its history was not equivalent to those of the unresolved siblings, and the investigation involved several overlapping technical and ordinary SEO changes.

### 4.7 Later redirect review and ongoing SEO changes

A subsequent investigation identified historical redirect chains on legacy paths that had not been fully eliminated by the earlier alignment work. Remediation was recorded. The omitted exact paths and redirect sequences are not necessary to explain the finding.

The later stored reports did not establish sustained recovery for the three unresolved original children. That does not prove that the corrections were ineffective. The timing of ordinary crawling and reprocessing was not fully established, and other work continued.

These records demonstrate the importance of testing the actual public URL variants and not treating an earlier routing correction as exhaustive validation of every historical combination.

### 4.8 A separate comparison: stored 404 versus successful live test

The later-added child P07 retained a stored Not found (404) result. A subsequent live inspection successfully fetched the page, allowed indexing in the tested context, and showed the intended declared canonical. An indexing request followed the live check.

The stored 404 remained present at the final monitoring checkpoint. These observations support a distinction between historical crawl information and current tested accessibility. They do not establish the precise recrawl schedule or prove that the URL's present indexing behavior is explained entirely by its historical unavailable response.

The P07 scenario is kept analytically separate from the original three unresolved children. It would be premature to assume they all share the same failure mechanism.

### 4.9 A within-checkpoint status change

At day 135, P02 was initially recorded as Discovered. A subsequent indexing request and later stored inspection observation were recorded at that checkpoint; the later P02 state was Unknown. Both values are retained in the public dataset. The other page values in the later row were carried forward from the checkpoint record rather than independently re-inspected as part of that specific change.

The ordering of a request and a subsequent report change cannot establish causation. Report processing, timing and events outside the observation window are possible explanations. Google also cautions that requesting another crawl does not guarantee index inclusion [5].

## 5. Longitudinal indexing observations

![Indexing history by anonymized page, relative monitoring day and categorical status](figures/indexing-status-heatmap.png)

The [indexing-history CSV](data/indexing-history.csv) reproduces all 35 rows of the structured diagnostic monitoring table using the original categorical values, stable page IDs and relative elapsed days from 2 August 2026. The earlier exploratory register is not merged into this CSV because it uses a different observation method. No individual calendar dates or actual addresses are included in the CSV itself.

| ID | Baseline record | First indexed observation | Final record |
| --- | --- | --- | --- |
| P01 | Duplicate canonical | Day 7 | Indexed |
| P02 | Discovered | Not observed | Unknown |
| P03 | Unknown | Not observed | Discovered |
| P04 | Discovered | Not observed | Unknown |
| P05 | Discovered | Day 64 | Indexed |
| P06 | Duplicate canonical (historical recorded value) | Day 24 | Indexed |
| P07 | No recorded value | Not observed | Stored 404 |

P06's initial value is a historical recorded state rather than evidence of a dedicated day-0 inspection. P07 has no recorded value before its first recorded checkpoint; those missing cells are not indexing failures. The later day-135 row is a specific P02 observation rather than a second complete cohort inspection.

The monitor uses first-observed milestones because repeated inspections reveal sampled states, not the exact moment of a search engine's internal transition.

![Selected research milestones, including distinct diagnostic actions and recorded observations](figures/research-timeline.png)

The [relative timeline](docs/research-timeline.md) explains the selected milestones. Temporal order is not a causal model.

## 6. Comparative analysis

| Page | Recorded pattern | Supported inference | Not established |
| --- | --- | --- | --- |
| P01 | Duplicate canonical, then Indexed from day 7 | Recovery of the preferred hub was reported | Sitemap alignment alone caused recovery |
| P06 | Duplicate canonical, then Indexed from day 24 | A related canonical exclusion resolved in the record | One validation request caused the outcome |
| P05 | Unknown/Discovered, then Crawled, then Indexed | The original child group can include an indexed page | A uniquely identified indexing success factor |
| P02–P04 | Unknown/Discovered; never recorded as Crawled or Indexed | Persistent unresolved states in the observation series | No actual crawl ever occurred; permanent exclusion |
| P07 | Stored 404 and successful live inspection | Historical report and current tested availability can differ | Current persistent HTTP 404 or the same cause as its siblings |

The within-site comparison helps narrow hypotheses but cannot isolate causal effects. Pages differ in their historical URLs, content and linking conditions. The dataset contains observations, not independently controlled experiments.

### 6.1 Supplementary evidence: the `/services/` path and URL relocation

**Research question.** Do otherwise accessible pages within the `/services/` path group show persistently different crawl or indexing outcomes from comparable pages outside that group?

The exploratory monitoring register, beginning 31 May 2026, records multiple dated observations on a broader set of URLs. The author supplied this register for review and reported relocating selected landing pages from the `/services/` path group to another, undisclosed path group on the same website. The destination URL entries are marked with an indexing-request status and then with a reported indexed/search-visibility status at the next explicitly dated observation. These coarse historical labels are not preserved URL Inspection categories. This is recorded temporal proximity, not a measured indexing latency or independent verification of the moment of index inclusion.

The exploratory register provides valid historical observations of search-result presence or absence and recorded actions, with manually recorded categories and incomplete coverage. The author did not preserve precise URL Inspection categories during the exploratory phase. The `De index` label means not observed in search results, rather than confirmed de-indexing. The historical labels are not mapped to the later structured categorical codes. Undated columns and ambiguous labels are excluded from this comparison; an indexing request is treated as an action, and missing entries are not taken to indicate exclusion. The register is not merged with the structured P01–P07 inspection dataset. Full page URLs, child slugs, other path names, individual observation dates, row-level records and additional numerical breakdowns are withheld. Only the parent prefix `/services/` is disclosed.

The broader historical record supports a qualitative difference in outcomes between path groups at reviewed checkpoints. It also records some URL non-observations in search results outside the affected group at those historical checkpoints; these are not verified inspection exclusions. The author subsequently clarified that all currently active, index-intended URLs outside the affected group are now indexed and that new or updated pages outside it generally obtain indexing quickly. This is a current author-reported operational observation, not an independently verified contemporary census or a measured distribution of indexing latency. Historical search-result non-observations do not contradict this later reported state. The contrast makes a site-wide crawl-capacity problem a less compelling primary explanation, although actual crawl capacity and URL-specific demand were not measured. Moreover, the old URL histories of the relocated pages are not uniformly absent from search results: at least some relocated content had a source URL marked indexed in the exploratory register. Destination observations consequently cannot be interpreted uniformly as first-ever indexing of previously excluded content.

The migration observations are compatible with a path-group-associated crawling or indexing difference. They are also compatible with rediscovery of the new URL, existing content or URL history, changes in redirect and canonical signals, internal-link discovery, or timing of indexing requests. The available evidence does not establish that content, templates, link signals, or all technical variables remained unchanged through relocation.

The earlier HTTP, routing and directive audits did not establish a current blanket blocking rule for the sampled child URLs after reviewed remediation work. This does not invalidate documented historical technical defects, nor does it exclude intermittent or unobserved behavior. P05 was itself reported indexed within the original child group, and the parent hub P01 was reported indexed. These outcomes weaken a universal exclusion hypothesis.

### 6.2 Distinguishing the path-group effect from the literal label `services`

Two hypotheses must be evaluated separately:

- **Path-group-associated behavior:** the `/services/` URL group may share historical, architectural, discovery or processing characteristics associated with less frequent confirmed ordinary crawling or different indexing outcomes. This remains a priority for investigation.
- **Literal directory-label effect:** the spelling or semantic meaning of the directory label `services` itself is hypothesized to adversely affect crawling or index selection. No causal evidence isolates that text string. Google's URL guidance recommends logical, readable URL structures [6]; it does not establish a prohibition applicable to the label studied here.

A relocation changes the URL identity, not merely a word in isolation. Google documents signal updates and reprocessing during URL migrations [7]. Its description of crawl demand includes URL inventory and URL-related signals [8]. Requesting indexing can facilitate discovery but does not guarantee inclusion [5]. These general references motivate competing explanations, not a finding about this website.

P07 is a separate diagnostic scenario: a later-added child retained a stored historical 404 after a successful live inspection. A recorded 404 on a child of this path group is relevant to historical retrieval, whereas a current successful live fetch does not establish ordinary recrawling or indexing [1, 9]. It is not evidence that the literal path label produces 404 responses.

The appropriate interim conclusion is that association with the `/services/` path is an open, testable hypothesis with suggestive comparative observations. The semantic or lexical explanation remains unestablished. Neither the correctness of all on-page factors nor a causal effect of changing the path has been demonstrated.

## 7. Hypotheses and findings

The [hypothesis register](docs/hypothesis-register.md) distinguishes hypotheses weakened by observed evidence from those that remain open. It includes the qualifications and examples of future diagnostic tests that could help distinguish the explanations.

### Confirmed historical findings in the research record

- Inconsistent public URL variants and canonical signals were documented.
- Historical sitemap output contained legacy or redirected entries.
- Intermittent sitemap HTTP failures were recorded; immediate post-refactor checks returned successful responses.
- Legacy redirect-chain issues were documented and remediation reported.
- P07's historical 404 was not reproduced in a subsequent live inspection.

### Confirmed recorded outcomes

- P01 and P06 were reported indexed in later observations.
- P05 moved through an observed crawled-but-not-indexed state to a reported indexed state.
- P02, P03 and P04 continued to show unresolved Unknown or Discovered states.
- The final monitored cohort contained three indexed URLs, two Unknown URLs, one Discovered URL, and one stored 404.
- Normal Search crawling of the unresolved targets could not be independently confirmed in the reviewed log samples, subject to evidence coverage and identity limitations.

The findings do not establish whether ordinary crawl scheduling, post-crawl decisions, legacy signals, semantic factors, or another mechanism explains the remaining state. A documented defect can justify remediation even when its effect on the core research question remains unknown.

## 8. Practical lessons

1. **Separate accessibility and indexing.** A successful live test or 200 response represents a particular diagnostic context and is not evidence of guaranteed index inclusion.
2. **Align all URL signals.** Check redirects, canonical declarations, sitemap URLs and internal links together. One individually correct signal may coexist with conflicting variants.
3. **Validate evidence coverage first.** Cross-check logs against a known request before interpreting an absent entry.
4. **Authenticate crawler identity.** Distinguish ordinary Search crawlers, diagnostic fetchers and unverified User-Agent matches.
5. **Use within-site comparisons carefully.** Divergent sibling-page trajectories can strengthen or weaken hypotheses without creating an experimental control.
6. **Separate stored and current states.** A historical 404 and a successful later live check can coexist.
7. **Record overlapping interventions.** Explain the limits of causal attribution rather than retrospectively assigning one successful outcome to one change.
8. **Treat defects and indexing outcomes as separate results.** Engineering corrections have value even when the effect on indexing has not been established.

## 9. Limitations

- Single-site observational investigation; no independent cross-platform experimental comparison was completed.
- Discrete inspection snapshots cannot establish the exact time or complete sequence of unobserved crawl and indexing events.
- Historical log archives and complete crawler-verification artifacts are incomplete. Normal crawl absence cannot be inferred from missing entries alone.
- Exploratory monitoring started on 31 May 2026 and detailed URL Inspection recording on 2 August 2026. Not every early action has an exact date or precise inspection category. The structured observations use elapsed days relative to the latter baseline.
- Multiple technical, content and linking interventions overlapped with ongoing website operations; no controlled counterfactual is available.
- Complete post-remediation validation of all legacy URL variants, infrastructure-output equivalence, continuous sitemap availability and metadata accuracy was not established.
- The exploratory register uses manual search-result observations, non-uniform coverage and a broader group of URLs. A search-result absence is not a confirmed historical index exclusion, and the early categories cannot be converted to precise inspection statuses. Relocation observations cannot isolate the effects of URL identity, migration signals, prior indexing, content, discovery or timing. They do not alter the primary 146-day monitoring series.
- No causal effect, ranking improvement, search traffic growth, conversion outcome or business uplift is asserted.
- Public evidence is minimized. There is no public mapping from IDs to URLs, raw log archive, or private configuration, limiting independent reproduction.
- This report is an edited public edition of historical research records. Tests were not independently repeated for this publication and no external peer review is claimed.
- De-identification reduces direct exposure but cannot eliminate inference from the author's public affiliations or the pattern of the released observations.

## 10. Next research questions

The following are methodological priorities rather than a disclosure of internal operational plans:

- Can complete, appropriately classified request evidence distinguish ordinary Search crawling from diagnostic fetches for the unresolved URLs?
- Are current canonical, redirect and indexing-directive signals consistent across representative URL variants?
- Can equivalent observations of page content, link structure and search intent quantify differences between the indexed and unresolved children?
- How stable are sitemap availability, response behavior and metadata quality across repeated checkpoints?
- Where practical, can future interventions be evaluated with a documented baseline and fewer simultaneous variables?
- Can a prospective comparison of genuinely distinct, comparable new pages across the `/services/` and alternative path groups control for publication timing, navigation exposure, sitemap behavior, HTTP responses, canonicals and indexing-request policy, and record time to first verified ordinary crawl and first observed index inclusion?

Future editions should extend the observations and revise the hypothesis register only when supporting evidence warrants a change.

## 11. Interim conclusion

The research identified historical technical problems and refined the diagnostic method without establishing a definitive cause of the persistent indexing issue. Three URLs in the monitored cohort were reported indexed at the final checkpoint; the primary unresolved child cohort had not achieved its intended outcome.

The central contribution is the separation of technical accessibility, discovery, verified ordinary crawler activity, canonical processing and index inclusion. The research also demonstrates how an initial assumption about crawler activity can change when evidence coverage and attribution are examined more carefully.

Whether the remaining URLs are infrequently selected for ordinary crawling or receive crawl and processing activity not adequately captured by the available evidence remains an open question. Association with the `/services/` path group warrants further investigation; the literal word `services` has not been identified as a causal factor. The investigation is therefore presented as a living case study, with its conclusions limited to the documented findings.

## References

These official interpretive sources explain general diagnostic and search behavior. They do not demonstrate a site-specific cause.

1. [Google Search Console: URL Inspection tool](https://support.google.com/webmasters/answer/9012289/)
2. [Google Search Central: Sitemaps overview](https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview)
3. [Google Search Central: Specify canonical URLs](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls)
4. [Google Crawling Infrastructure: Verify requests from Google crawlers and fetchers](https://developers.google.com/crawling/docs/crawlers-fetchers/verify-google-requests)
5. [Google Search Central: Ask Google to recrawl your website](https://developers.google.com/search/docs/crawling-indexing/ask-google-to-recrawl)
6. [Google Search Central: URL structure best practices](https://developers.google.com/search/docs/crawling-indexing/url-structure)
7. [Google Search Central: Site moves with URL changes](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes)
8. [Google Crawling Infrastructure: Crawl budget management](https://developers.google.com/crawling/docs/crawl-budget)
9. [Google Crawling Infrastructure: HTTP status codes](https://developers.google.com/crawling/docs/troubleshooting/http-status-codes)
10. [Google Search Central: Google Search operators and their limits](https://developers.google.com/search/docs/monitor-debug/search-operators)

---

**Research status:** In progress · **Edition:** v0.1.2 · **Observation cutoff:** Structured day 146 (overall day 209).
