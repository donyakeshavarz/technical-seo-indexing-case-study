# Hypothesis register

Assessments distinguish exploratory search-result observations beginning 31 May 2026 from the primary structured URL Inspection record beginning 2 August 2026 and ending at structured day 146 (overall research day 209). No numerical confidence scores or causal claims are assigned.

| Hypothesis | Interim assessment | Supporting or qualifying evidence | Potential discriminating check |
| --- | --- | --- | --- |
| Persistent robots or indexing-directive restriction | Weakened in tested samples | Successful live tests; no relevant restriction found in reviewed responses | Recheck representative current responses and directives |
| Incorrect declared self-canonical | Weakened in sampled final URLs | Correct declarations were observed; Google selection can differ | Compare declared and selected canonical evidence |
| Legacy variant and canonical consolidation | Open | Historical equivalent variants, conflicting signals and redirects were identified | Audit representative legacy routes and current public signals |
| Persistent present HTTP failure for all children | Weakened | Sampled successes; P07's stored 404 differed from a later live result | Compare current and historical access evidence |
| Blanket prohibition across the landing-page section | Strongly weakened | P01 and P05 were reported indexed | Investigate differences between the unresolved and indexed URLs |
| Missing targets from sitemap | Weakened at reviewed checkpoints | Target coverage was observed; historical mapping issues existed | Verify representative current sitemap entries and signals |
| Persistent sitemap failure | Weakened, not ruled out | Historical intermittent failures; three successful immediate post-refactor checks | Monitor retrieval, reliability and metadata repeatedly |
| Site-wide access failure | Weakened, conditional issues remain possible | Crawler-related activity on other pages and successful live fetches | Compare relevant request classes and response behavior |
| Orphan pages or excessive crawl depth | Weakened in sampled audits | Direct HTML navigation and links existed | Compare link accessibility and source-page behavior |
| Normal Search crawl selection or scheduling | Open; priority for further investigation | Persistent Unknown/Discovered records; verified ordinary target crawling not confirmed in reviewed samples | Strengthen coverage and authentication of normal crawler evidence |
| Post-crawl index selection or exclusion | Open; insufficient evidence | The unresolved originals have no observed category 2 or 3; coverage is incomplete | Establish verified normal crawling before interpreting post-crawl mechanisms |
| Semantic or template overlap | Open | Qualitative similarities were considered; no quantitative comparison established | Compare versioned content and page characteristics |
| Hub/child search-intent overlap | Open | Page roles were differentiated; no causal attribution established | Analyze equivalent page intent and content evidence |
| Internal linking and discovery signals | Open | Linking was present and evolving; independent effects not measured | Record comparable link and source-crawl evidence |
| General crawl capacity limitation | Not a leading explanation | Other URLs showed crawl activity; actual scheduling capacity not measured | Assess relevant aggregate and URL-level evidence without assuming unlimited capacity |
| Report lag or omitted inspection fields | Interpretive limitation | Stored and live reports and missing fields can differ | Maintain versioned observations without inferring causation |
| P07 reprocessing after historical unavailable response | Open, separate scenario | Stored 404 persisted after successful live test | Compare later verified crawl and stored status |
| Site-wide platform change | Too early to assess | A later architecture change was reported; no independent measured impact | Establish before/after public-output and crawl evidence |
| Crawl or indexing difference associated with the `/services/` path group | Open; priority for investigation | Exploratory search-result comparisons, author-reported rapid indexing across other current active pages, and relocated destination observations; historical search-result non-observations and previously reported source indexing qualify the pattern | Prospectively compare genuinely distinct, matched new pages across path groups with equivalent publication and discovery conditions |
| Literal directory-label effect (`services`) | Unestablished; distinct from path-group association | No literal-string isolation; P01 and P05 indexed, and relocation changes URL identity and potentially other signals | Seek reproducible evidence that distinguishes label text from group history and routing, rather than inferring it from migration |

The leading question remains whether the unresolved original child pages are selected infrequently for ordinary Search crawling, or whether normal crawl and processing events outside the available evidence are followed by canonical or index-selection decisions. Path-group association is a prospective comparative research question; the literal label is not an established mechanism. See section 6 of the [case study](../CASE-STUDY.md).
