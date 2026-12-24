# ZMRTY Data and Software Rights Policy

Status: Engineering policy; not a legal opinion. Apply before any source is collected, downloaded, transformed, trained on, deployed, or distributed.

## 1. Objective

Build ZMRTY using data and software that may lawfully be used for internal research and, where intended, commercial products and enterprise licensing. Preserve ZMRTY's independently developed models, source code, feature engineering, pipelines, and other proprietary intellectual property.

## 2. Source acceptance gate

Every source must have a recorded entry in the source register before use:

- Source name, owner/provider, canonical URL, retrieval method, and date checked.
- Exact dataset, table, endpoint, repository path, version, and relevant files.
- Applicable data license, software license, terms of service, API terms, and attribution requirements.
- Whether commercial use, modification, model training, storage, derived outputs, and redistribution are permitted.
- Any restrictions, required notices, share-alike obligations, rate limits, retention rules, and termination terms.
- Evidence supporting the decision (license text, provider terms, written permission, or counsel review).

A repository's code license does not automatically license its datasets, and public availability is not permission to scrape or reuse.

## 3. Preferred material

Use, in this order:

1. Facts and statistics independently collected from sources whose access and reuse are lawful.
2. U.S. government works verified to be public domain or otherwise explicitly reusable, after checking exceptions and third-party content.
3. Data explicitly dedicated to the public domain (for example, CC0), after verifying provenance and third-party rights.
4. Commercial-use-compatible open data licenses, only after recording and satisfying every condition.
5. Directly licensed provider data or written permission, only after approval of the applicable terms and cost.

Facts are generally not protected by U.S. copyright, but original expression and creative selection/arrangement of compilations may be protected. Contract terms, website/API terms, privacy, publicity, trademark, database rights outside the U.S., and other laws may also apply. Do not assume a factual record is unrestricted merely because it contains facts.

## 4. Excluded unless specifically cleared in writing

- Unauthorized scraping, circumvention, or bypassing access controls or rate limits.
- Sources with unclear ownership, provenance, license, or conflicting terms.
- Noncommercial-only data or software for any commercial ZMRTY use.
- Share-alike/reciprocal data or code that could require disclosure or relicensing of ZMRTY models, applications, or derivatives.
- Proprietary sportsbook feeds, odds histories, or bookmaker content without suitable permission and commercial rights.
- User-generated content, articles, images, commentary, and other expressive material not licensed for the intended use.
- Any source whose terms prohibit the intended collection, storage, model training, commercial use, or redistribution.

No source is approved merely because it is on GitHub, has an MIT-licensed loader, or can be downloaded without a login.

## 5. Model and data separation

- Keep prediction inputs and model training independent of sportsbook prices and betting-market consensus, consistent with ZMRTY's model specification.
- Odds and line movement, when lawfully licensed, are downstream evaluation and price-comparison data only.
- Store raw source records separately from normalized and derived datasets.
- Record provenance and transformations for every feature and training dataset.
- Do not copy another project's model, code, weights, or proprietary implementation without a compatible license and documented approval.
- Do not train on excluded data or use it to validate commercial claims.

## 6. Software dependency rules

- Inspect the license of each dependency and relevant transitive dependency.
- Prefer permissive software licenses (MIT, BSD, Apache-2.0) after checking notices, patent clauses, attribution, and compatibility.
- Review GPL, AGPL, LGPL, MPL, SSPL, source-available, custom, and no-license dependencies individually; do not assume they are compatible with proprietary distribution.
- A repository with no license is not approved for copying, modification, or incorporation.
- Preserve required copyright, license, NOTICE, and attribution files.

## 7. Operational controls

- Maintain a machine-readable source register and a software bill of materials.
- Pin source versions, commit hashes, dataset release IDs, and retrieval timestamps.
- Use approved API access and documented rate limits; retain provider receipts/permissions where applicable.
- Add automated checks that block unapproved sources from training and production.
- Re-review terms when a provider changes its license, API, or terms.
- On a rights concern, quarantine the affected data, stop new ingestion, preserve audit evidence, and obtain legal review before reuse or deletion.

## 8. Initial repository-specific notes

- nflverse publishes most data under CC-BY 4.0, while certain FTN data is CC-BY-SA 4.0. Do not ingest FTN/share-alike material into ZMRTY absent specific written legal approval. CC-BY material is not public domain; it may be considered only when attribution and all applicable terms can be met.
- MIT licensing of a data-loader package licenses the code, not automatically every dataset downloaded by that package.
- College-football and other sports datasets require the same dataset-by-dataset review; do not infer rights from the repository or wrapper license.
- Sportsbook Review scraping code and scraped odds are not approved for production collection or commercial backfill absent written authorization covering the collection method and intended use.

## 9. Approval boundary

This policy authorizes research and documentation only. It does not authorize paid subscriptions, API purchases, free trials that require payment details, provider agreements, external commitments, or deployment of third-party data. Obtain the owner's explicit approval before any such step.

## 10. Disclaimer

This is an internal engineering control, not legal advice or a guarantee of compliance. Obtain qualified intellectual-property/privacy counsel review before commercial launch, enterprise licensing, or use of any ambiguous source.
