# GitHub profile and README

GitHub's default repository search looks at the **name, description, and
topics**. Searching README text requires `in:readme`. Write the About section
so it works on its own in a list of search results.

## Write the About section

Describe the product category, who or what it works with, and the task it
performs. Pick terms that potential users already use. Link the Website field
to the official project site or its public documentation when available.

For example, based on the [rko README](https://github.com/kaptain-sh/rko/blob/8d3d73b424e20b514189f92d20141d05eb203058/README.md):

| Field | Suggested copy |
| --- | --- |
| Description | Build OCI container images for Rust applications and deploy Kubernetes manifests without a Dockerfile. |
| Topics | `rust`, `container-images`, `oci`, `kubernetes`, `cli` |

Choose topics that describe supported features. Avoid unrelated popular tags.
If a project is an add-on, name its host project and link back to it.

## Give the README a clear first screen

1. **Name and purpose.** State the job the project does. Put early development status or a critical prerequisite near this sentence.
2. **One primary action.** Link directly to a working example, a demo, or the first successful run. Use a descriptive link label.
3. **Visible result.** Show a [product view or terminal example](product-visuals.md) and explain how to recognize success.

### Logo and layout

Use a compact logo above the project name. Keep the name as a single text
heading so it remains searchable. Center the logo, name, and short description
as one group, then left-align the guide content. If a project has no logo,
start with its name.

Use the [social preview](social-preview.md) for shared links. A wide card with
its own title becomes hard to read at logo size. Keep the first screenshot
on its own line so it never squeezes the introduction into a narrow column.
Check the layout on a narrow screen and in both GitHub themes.

### After the introduction

Group features by task. Link each to the relevant guide. Put platform
support, limitations, and comparisons near the features they qualify. Keep
contributor setup and long reference tables in linked documents.

### Example opening for rko

> **rko** builds OCI container images from Rust applications with Cargo.
> You can package a service without writing a Dockerfile.
>
> [Build the example controller](https://github.com/kaptain-sh/rko/blob/8d3d73b424e20b514189f92d20141d05eb203058/README.md#get-started)
> and use the returned image reference in a Kubernetes deployment.
> The example requires a registry namespace you can push to.

## Check the result

Try a category search such as `rust container-images in:topics` and a README
search such as `"without a Dockerfile" in:readme`. Inspect the result snippet
and open the primary link while signed out. Search indexing can lag behind edits.

## References

- [GitHub repository search](https://docs.github.com/en/search-github/searching-on-github/searching-for-repositories)
- [GitHub README guidance](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)

---

[Kaptain Compass](../README.md) · [Discoverability checklist](README.md)
