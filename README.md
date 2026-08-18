# make-analog-archive-collage

A Codex skill for turning portraits, travel photos, and scene references into photo-led analog archive editorial collages.

The skill combines photorealistic photography with warm ivory archival paper, irregular torn-photo windows, graphite or contour drawings, pale watercolor, restrained halftone, and sparse archive metadata.

## What it supports

- **Route A — photo restyle:** preserve the supplied photo's person, action, clothing, props, and scene while rebuilding its presentation as an archive collage.
- **Route B — person in a new scene:** preserve the person from one image and integrate them into a supplied or described environment before applying the collage language.

The workflow inspects the references, selects a layout, writes a structured image prompt, waits for explicit confirmation, then generates and reviews the result.

Foreground body-part or prop extensions are optional. They are used only when the source pose, crop, silhouette, anatomy, and perspective support a faithful crossing. Otherwise the subject stays intact inside the photo and the collage relies on other supported layers.

## Install for Codex

With GitHub CLI:

```powershell
gh skill install jermaine123123/make-analog-archive-collage --agent codex --scope user
```

Or copy this directory to:

```text
%USERPROFILE%\.codex\skills\make-analog-archive-collage
```

## Repository layout

```text
SKILL.md
agents/openai.yaml
references/
  layout-templates.md
  prompt-schema.md
  quality-checklist.md
  route-a-photo-restyle.md
  route-b-person-scene.md
  style-grammar.md
```

## License

MIT. See [LICENSE](LICENSE).
