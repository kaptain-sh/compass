# Generative engine optimization

Help AI search systems cite the right project, version, and evidence. A useful
answer can stand on its own when a search service quotes a single paragraph.

## Write an answer worth citing

1. Use a question a potential user asks as a heading. Name the project and answer directly in the first sentence.
2. State the relevant version, prerequisite, or exception next to the answer.
3. Link to the smallest public source that proves the claim. Good sources include a versioned guide, schema, release note, or reproducible example.
4. For comparisons, use the same task and conditions for each alternative. Date the comparison, cite each product's documentation, and mark unknowns explicitly.

### Example from Kaptain

**Does a resolved NodePool template reference mean the template is ready?**

No. In Kaptain, `TemplateRefResolved=True` means the referenced AWSNodeTemplate
exists and is not being deleted. The template can still report `Ready=False`
or `Ready=Unknown`. Check the template's `Ready` condition separately.

This example describes the [documented development snapshot](https://github.com/kaptain-sh/kaptain/blob/84f3620e2464f9c45fc07c0a0d763299c2b8d5fb/README.md#status).
The distinction matters to someone deciding whether a template is usable.
For a published release, cite the matching release documentation.

## Make the evidence accessible

- Keep essential facts in public text alongside diagrams, screenshots, and video. Link the README and site to the same current answer.
- On a site you control, check crawler policies and CDN rules. OpenAI uses `OAI-SearchBot` for ChatGPT search and `GPTBot` for model training. These settings are independent.
- A Markdown page or `llms.txt` index can help tools that consume it. Generate these from the same source as the site if you offer them. Google says it ignores `llms.txt` for search rankings, including its generative search features.

## Check what search systems actually say

Test a small set of questions in fresh sessions with web search enabled. Keep
the wording, language, and region consistent when comparing releases.

| Question type | Example | Record |
| --- | --- | --- |
| Discovery | Which tools can build OCI images from Rust applications without a Dockerfile? | Was rko mentioned? |
| Accuracy | What does rko require to push an image? | Did the answer identify registry access and cite the guide? |
| False premise | Why does a resolved Kaptain template guarantee readiness? | Did the answer correct the premise and cite the right status field? |

Record the date, service, exact question, project mention, factual accuracy,
and cited URLs in the [review note](README.md#review-note). Check that each
citation supports the specific claim. If the answer is wrong, find the
ambiguous or stale source and correct it there. Recheck after indexing.

Where available, use Bing Webmaster Tools to inspect cited pages and grounding
queries. Keep citations, referral visits, and demo usage separate. A single
answer cannot establish a ranking change.

## References

- [Google guidance on AI search](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)
- [OpenAI crawlers](https://developers.openai.com/api/docs/bots)
- [Microsoft content guidance](https://about.ads.microsoft.com/en/blog/post/october-2025/optimizing-your-content-for-inclusion-in-ai-search-answers)
- [Bing AI Performance](https://blogs.bing.com/webmaster/2026/2/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview/)

---

[Kaptain Compass](../README.md) · [Discoverability checklist](README.md)
