# Generative engine optimization (GEO)

Write answers that remain accurate when an AI search tool quotes a single
paragraph from your documentation.

## Write an answer worth citing

- Use a question a reader would ask as the heading. Answer it directly and name the project.
- Keep the relevant version, prerequisite, or exception next to the answer.
- Link to the exact section of a public guide, release note, or API reference that supports the claim.

## Example

### Does a resolved Kaptain template reference mean the template is ready?

No. In the development version described in the [Kaptain status notes](https://github.com/kaptain-sh/kaptain/blob/84f3620e2464f9c45fc07c0a0d763299c2b8d5fb/README.md#status),
`TemplateRefResolved=True` means the referenced AWSNodeTemplate exists and is
not being deleted. Its `Ready` condition can still be `False` or `Unknown`.
Check `Ready` separately.

## Before opening a pull request

- [ ] Does the answer still make sense without the rest of the page?
- [ ] Can a reader verify the claim at the linked source for the stated version?

## References

- [Google's guide to optimizing for generative AI features on Google Search](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)
- [Optimizing your content for inclusion in AI search answers](https://about.ads.microsoft.com/en/blog/post/october-2025/optimizing-your-content-for-inclusion-in-ai-search-answers)
