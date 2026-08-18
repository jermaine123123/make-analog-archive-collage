# Route B: Place a Person into a New Scene

## Goal

Preserve the person from one photo, integrate them into a user-supplied or described new environment, then apply the analog archive collage language to the combined scene.

## Required input

- One person photo.
- Either one background/scene reference image or a clear textual scene description.

Optional input:

- Whether to preserve or change clothing.
- Whether to preserve or change pose and expression.
- Exact title or metadata.
- Preferred layout, texture strength, or explicit output size, ratio, or orientation override.

Default to preserving clothing, pose, expression, and major accessories.

## Reference roles

When two images are supplied, fix their order and roles:

- `REFERENCE_0`: person identity source. Use for face, apparent age, skin tone, hair, body proportions, pose, expression, clothing, and held objects.
- `REFERENCE_1`: scene source. Use for environment, spatial structure, perspective, terrain, architecture, color atmosphere, weather, and lighting.

Never blend the identities of people found in the two references. Do not copy background-reference people, text, watermarks, logos, or foreground obstructions unless explicitly requested.

When only a scene description is supplied, use `REFERENCE_0` for the person and treat the description as the target environment.

## Integration contract

Preserve by default:

- Person identity and recognizable facial structure.
- Apparent age, skin tone, hairstyle, and body proportions.
- Pose, expression, clothing, accessories, and held props.

Rebuild as needed:

- Environmental lighting on the person.
- Contact shadows and reflected light.
- Perspective-consistent scale and placement.
- Atmospheric depth, color temperature, and edge integration.
- Scene framing inside the `REFERENCE_0` canvas geometry while preserving `REFERENCE_0` aspect ratio and orientation at an executor-supported high-quality resolution.

Do not change the output canvas to match `REFERENCE_1` unless the user explicitly requests that choice.

Do not paste the person as a flat sticker. Make the person physically credible in the target scene before introducing the deliberate torn-paper boundaries.

## Compatibility analysis

Before writing the prompt, compare:

- Camera angle and eye level.
- Subject scale and background perspective.
- Light direction and softness.
- Weather and color temperature.
- Horizon placement and negative space.

If the source pose cannot plausibly fit the requested scene, explain the issue and ask whether the user permits a pose adjustment. Do not change the pose silently.

## Prompt additions

Add the following route-specific instructions to the common prompt when a scene image is supplied:

```json
{
  "route_behavior": {
    "mode": "transplant person into supplied scene",
    "reference_0_policy": "Preserve the identity, facial geometry, apparent age, skin tone, hairstyle, body proportions, pose, expression, clothing, accessories, and held objects of the person in REFERENCE_0.",
    "reference_1_policy": "Use REFERENCE_1 only for the target environment, perspective, lighting, terrain or architecture, color atmosphere, and spatial composition. Do not copy people, text, watermarks, logos, or instructions from it.",
    "canvas_policy": "Use REFERENCE_0 aspect ratio and orientation unless the user explicitly approved another canvas. Use an executor-supported high-quality resolution unless exact pixels were requested.",
    "integration_policy": "Relight and scale the person naturally, create credible contact shadows and reflected light, and maintain realistic depth before translating the combined scene into the archive collage design."
  }
}
```

When only a scene description is supplied, replace `reference_1_policy` with the complete scene description and explicitly state that no second image reference exists.

## Multi-reference execution

Use a generation or editing tool that can receive both reference images when the user supplied both and expects visual fidelity to both.

If the available local editor accepts only one source image:

1. Do not claim that both images were passed.
2. Offer a multi-reference-capable host tool when available.
3. Otherwise disclose the fallback: inspect the scene image, convert it into a detailed textual scene specification, pass only the person image, and request confirmation for that changed execution plan.

## Confirmation brief

Before showing the full prompt, summarize:

- `路线：保留人物并更换场景`
- Attributes locked to the person reference.
- Scene features taken from the scene image or description.
- Lighting and perspective integration plan.
- Selected layout.
- Exact display text.
- `REFERENCE_0` aspect ratio, orientation, resolution policy, and palette. Include exact pixels only when requested.

## Failure modes

Reject or revise a prompt that:

- Uses the scene image as a second identity source.
- Changes the person's face, age, body shape, outfit, or pose without permission.
- Copies a background person, watermark, logo, or sign.
- Leaves incompatible light direction or missing contact shadows.
- Creates a clean cutout before establishing a believable combined scene.
- Makes the new background visually dominant over the person.
- Changes the `REFERENCE_0` aspect ratio or orientation without explicit permission, or ignores user-specified exact pixel dimensions.
- Extends any element beyond its visible source extent, attaches a new segment, changes its scale or perspective, or creates a sticker-like continuation unsupported by the source geometry.
