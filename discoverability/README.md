# Discoverability checklist

Use the full checklist for a launch. For a routine release, review the claims,
links, and screenshots affected by the change.

Pick one real question a potential user might ask without knowing the project
name. For example, “How can I package a Rust service as a container image
without writing a Dockerfile?” Follow that question from search to a working
example. Record any missing or misleading step.

## Find the project

- [ ] The [GitHub description and topics](github-profile.md) include the product category, platform, and a concrete task.
- [ ] The README and website agree on the project name, scope, maturity, and primary next step.
- [ ] A public [documentation page](seo.md) answers the question at a stable URL and identifies the applicable version.

## See it in action

- [ ] The first screen explains what the project does and links to a demo, example, or quick start.
- [ ] A [screenshot, recording, or worked example](product-visuals.md) shows the outcome. Hiding the media still leaves a useful explanation.
- [ ] The [social preview](social-preview.md) is recognizable at thumbnail size. A reviewer has checked all public media for sensitive information.

## Verify the claims

- [ ] A reader can follow a link from each key claim to a release, example, reference, or reproducible measurement.
- [ ] The page distinguishes current support from plans and states any prerequisite that changes the answer.
- [ ] A reviewer tried the [AI search questions](geo.md) and recorded factual errors and missing sources separately from missing mentions.

Skip items that do not apply and say why. A search result can vary by location,
time, and provider. Judge the release by the accuracy and accessibility of the
published material. Track search visibility over time.

## Review note

Copy this into the release discussion. Include public links and synthetic
examples only.

```md
- Project and version
- User question
- Page that answers it
- Demo or screenshot
- Review date and search surface
- What the result got right or wrong
- Correction, owner, and next check
```

---

[Back to Kaptain Compass](../README.md)
