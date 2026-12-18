# SaaS AI-readiness benchmark
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25388502.svg)](https://doi.org/10.5281/zenodo.25388502)

Homepage machine-readability scores for 40 SaaS sites — 20 in the US market, 20 in the Chinese market — measured with the same 15 checks, one run per site.

Published by [Quonly](https://quonly.com). Full write-up: [Why Chinese SaaS sites score 14 points lower on AI search](https://quonly.com/blog/saas-geo-benchmark-us-vs-cn).

## Headline numbers

| Dimension | US (20 sites) | China (20 sites) | Delta |
| --- | --- | --- | --- |
| Total | 87 | 73 | −14 |
| Technical | 93 | 90 | −3 |
| Structure | 84 | 56 | −28 |
| Content | 83 | 70 | −13 |

Technical readiness is level between the two samples. The gap sits almost entirely in structure — how the page is packaged for a machine to read.

## Pass rates

| Check | US | China | Delta |
| --- | --- | --- | --- |
| HTTPS | 100% | 100% | 0 |
| canonical | 100% | 50% | −50 pp |
| sitemap | 90% | 75% | −15 pp |
| Single H1 | 80% | 55% | −25 pp |
| JSON-LD | 90% | 35% | −55 pp |
| Organization | 80% | 25% | −55 pp |
| llms.txt | 80% | 55% | −25 pp |
| Server-rendered body | 95% | 80% | −15 pp |
| Image alt | 50% | 40% | −10 pp |
| FAQ markup | 0% | 0% | 0 |

## What is measured

15 checks per homepage: HTTPS, sitemap, AI crawler access, canonical, viewport, H1, meta description, Open Graph, JSON-LD, FAQ markup, hreflang, llms.txt, server-rendered body text, image alt coverage, page title.

Scores are weighted 35% technical, 30% structure, 35% content. The rules are mechanical and reproducible — no manual judgement, no paid APIs, one crawler User-Agent, no login.

## Data

- `data/us-saas-ai-readiness-2026-12.csv` — 20 US SaaS homepages, collected 2026-12-08.
- `data/entity-test-2026-12-15.csv` — 288 LLM responses: 12 brands × 4 engines × 2 prompts × 3 runs, collected 2026-12-15.

## Limitations

- Homepages only. Blog, docs and pricing pages can behave very differently.
- One run per site, one User-Agent. Some sites serve different HTML to different crawlers or regions.
- The sitemap check only requests `/sitemap.xml`; a site publishing its sitemap elsewhere is scored as failing.
- Representative picks, not a random sample.
- The scoring excludes content quality, backlinks and brand signals. It predicts neither rankings nor citation counts.

Version note: these scores come from Audit v1, the 15-check build. The current audit at quonly.com runs 20 checks, so results are not directly comparable.

## Citation

> Quonly, *SaaS AI-readiness benchmark*, December 2026. https://quonly.com/blog/saas-geo-benchmark-us-vs-cn

## License

Data is released under CC BY 4.0 — use it, quote it, just credit Quonly and link back.
