# make-analog-archive-collage

A Codex skill for turning portraits, travel photos, and scene references into photo-led analog archive editorial collages.

The skill combines photorealistic photography with warm ivory archival paper, irregular torn-photo windows, graphite or contour drawings, pale watercolor, restrained halftone, and sparse archive metadata.

## What it supports

- **Route A — photo restyle:** preserve the supplied photo's person, action, clothing, props, and scene while rebuilding its presentation as an archive collage.
- **Route B — person in a new scene:** preserve the person from one image and integrate them into a supplied or described environment before applying the collage language.

The workflow inspects the references, selects a layout, writes a structured image prompt, waits for explicit confirmation, then generates and reviews the result.

Foreground body-part or prop extensions are optional. They are used only when the source pose, crop, silhouette, anatomy, and perspective support a faithful crossing. Otherwise the subject stays intact inside the photo and the collage relies on other supported layers.

## Install for Codex

This is a file-based Codex skill and has no npm runtime dependencies. You do not need GitHub CLI to install it.

### Option 1: Git clone (recommended)

Windows PowerShell:

```powershell
$skillDestination = Join-Path $env:USERPROFILE '.codex\skills\make-analog-archive-collage'
git clone https://github.com/jermaine123123/make-analog-archive-collage.git $skillDestination
```

macOS or Linux:

```bash
git clone https://github.com/jermaine123123/make-analog-archive-collage.git "$HOME/.codex/skills/make-analog-archive-collage"
```

### Option 2: Download the ZIP directly

Windows PowerShell:

```powershell
$skillDestination = Join-Path $env:USERPROFILE '.codex\skills\make-analog-archive-collage'
$archivePath = Join-Path $env:TEMP 'make-analog-archive-collage-main.zip'
$extractPath = Join-Path $env:TEMP 'make-analog-archive-collage-main'
Invoke-WebRequest -Uri 'https://github.com/jermaine123123/make-analog-archive-collage/archive/refs/heads/main.zip' -OutFile $archivePath
Expand-Archive -LiteralPath $archivePath -DestinationPath $extractPath -Force
New-Item -ItemType Directory -Path $skillDestination -Force | Out-Null
Copy-Item -Path (Join-Path $extractPath 'make-analog-archive-collage-main\*') -Destination $skillDestination -Recurse -Force
```

macOS or Linux:

```bash
skill_destination="$HOME/.codex/skills/make-analog-archive-collage"
archive_path="/tmp/make-analog-archive-collage-main.zip"
extract_path="/tmp/make-analog-archive-collage-main"
curl -L 'https://github.com/jermaine123123/make-analog-archive-collage/archive/refs/heads/main.zip' -o "$archive_path"
mkdir -p "$extract_path" "$skill_destination"
unzip -q -o "$archive_path" -d "$extract_path"
cp -R "$extract_path/make-analog-archive-collage-main/." "$skill_destination/"
```

The final installed directory should contain `SKILL.md` directly at its root:

```text
%USERPROFILE%\.codex\skills\make-analog-archive-collage\SKILL.md
```

or on macOS/Linux:

```text
~/.codex/skills/make-analog-archive-collage/SKILL.md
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
