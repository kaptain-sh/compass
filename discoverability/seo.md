# Search engine optimization for project sites

Give each recurring user question a public page with a stable address.
Start with the question, the answer, and any condition that limits it.
Use descriptive links from the repository and the documentation navigation.

## Example page brief

| Element | Example for a Rust container builder |
| --- | --- |
| User question | How do I build a container image for a Rust service without a Dockerfile? |
| Page title | Build Rust container images without a Dockerfile using rko |
| Path | `/guides/build-rust-container-image/` |
| Opening | rko builds your Rust binary with Cargo and packages it in an OCI base image. To push the result, choose a registry namespace you can write to. |
| Proof | A copyable example, the expected image reference, and a link to supported platforms |
| Link from the README | Build your first Rust container image |

Use a distinct title and description for each page. Write for the reader who
lands directly on it. Include a link to the next useful task.

## Publish and maintain

- Render headings, explanations, code, and links in the public HTML. Provide a public walkthrough for a feature behind sign-in.
- Link the preferred URL from navigation and the sitemap. Check that it returns a successful response and has no unexpected `noindex` directive or crawler block.
- Use a canonical URL for duplicate copies. Keep distinct version guides independently addressable when their instructions differ. Label archived versions and link to the current guide.
- Give translations separate URLs. Use reciprocal `hreflang` links for equivalent translations and a canonical URL in each page's own language.
- Redirect moved pages to the closest equivalent. Update incoming links when changing a slug.
- When a release changes a prerequisite or default, update the example, screenshot, and support statement together.

## Check a release

Open the page while signed out. Follow the README link, switch versions, and
verify that the visible instructions match the selected release. For a site
you control, inspect the preferred URL in Search Console and review the queries
leading to that page. Track demo visits separately from search impressions.

## References

- [Google SEO starter guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)
- [Localized versions](https://developers.google.com/search/docs/specialty/international/localized-versions)
- [Canonical URLs](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls)

---

[Kaptain Compass](../README.md) · [Discoverability checklist](README.md)
