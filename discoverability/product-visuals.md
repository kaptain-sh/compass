# Screenshots and demos

Choose one question for each visual. A useful first image lets a visitor see
what changes after using the product.

| Product | First visual | Keep in the surrounding text |
| --- | --- | --- |
| Web or desktop UI | A focused view of the user completing a task | Where to start, what to look for, and what the result means |
| CLI | A short command and its result, optionally followed by a recording | Copyable command, prerequisites, and expected output |
| Controller or library | A small input and the resulting state or output | The condition that changed and what it guarantees |

## Prepare the capture

- Use a demo environment with fictional identities, resources, and measurements. Check browser tabs, terminal prompts, notifications, URLs, and every frame for sensitive information.
- Crop unused space. Keep enough context to identify the page and selected control. If labels are unreadable at README width, use a detail view.
- For a workflow, show the starting state, one action, and the outcome. Include a still image or text walkthrough for readers who skip motion. Add captions to narrated demos.
- Keep media in a predictable location and use descriptive relative paths. Identify the version if the interface differs across supported releases.

## Example for a cluster dashboard

The following Markdown illustrates a fictional screen. Supply your own capture
and confirm the text matches the visible state.

```md
### Find workloads waiting for capacity

Open Workloads and filter by Pending to see which deployments need attention.

![Workloads filtered to Pending, with the demo-api deployment selected](docs/images/pending-workloads.svg)

The selected deployment's events show why its pods have not been scheduled.
```

The heading names the task. The alt text describes the visible state. The
caption explains what the reader can learn. Keep critical information available
in text even when a video or chart conveys it visually.

For examples of different formats, see [Headlamp's UI gallery](https://github.com/kubernetes-sigs/headlamp/tree/1ddbdbae1e23#screenshots)
and [rko's terminal demo](https://github.com/kaptain-sh/rko/tree/8d3d73b424e20b514189f92d20141d05eb203058).

## References

- [Google image guidance](https://developers.google.com/search/docs/appearance/google-images)
- [GitHub image syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#images)

---

[Kaptain Compass](../README.md) · [Discoverability checklist](README.md)
