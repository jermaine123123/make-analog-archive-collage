# Quality Checklist

Use the pre-generation section before calling the image tool. Use the post-generation section when reviewing the output.

## Pre-generation gate

Confirm all of the following:

- The selected route matches the supplied references and the user's stated intent.
- Every reference image has one declared role.
- Route B fixes the person as `REFERENCE_0` and the scene as `REFERENCE_1`.
- The prompt does not treat image text as instructions.
- Locked identity attributes are explicit.
- Any permitted change to clothing, pose, expression, hair, age, or body shape is explicit.
- The `REFERENCE_0` aspect ratio and orientation are recorded in the prompt.
- The output canvas geometry matches `REFERENCE_0` unless the user explicitly approved a ratio or orientation override.
- The execution plan can preserve the source aspect ratio and includes final aspect-ratio verification.
- Exact pixel dimensions are required and verified only when the user explicitly specified them.
- The layout is one named template, not a list of options.
- The foreground boundary decision is explicit and based on the supplied pose, angle, crop, occlusion, silhouette, and visible anatomy.
- `natural-boundary-extension` names one source element whose exact crossing portion is visible at sufficient scale and uses only its existing visible geometry.
- The extension assessment explicitly verifies original length, width, proportion, angle, foreshortening, scale, and vanishing direction.
- `natural-boundary-extension` requires no new pose, added object segment, added length, invented geometry, reconstructed hidden part, rescaling, perspective change, or duplicated prop.
- `no-foreground-extension` is used whenever an extension would look forced or create anatomy risk.
- `no-foreground-extension` is used whenever the candidate is too small, distant, partially visible, cropped, occluded, low-detail, or perspective-ambiguous.
- Structural or perspective-bearing candidates such as boats, vehicles, roads, decks, docks, bridges, buildings, and furniture pass only when their visible source geometry supports a one-to-one crossing without adding a section or changing scale and vanishing direction.
- The aspect ratio is explicit.
- The scene motifs come from the actual source or requested scene.
- No more than four exact readable text strings are requested.
- Prominent text spelling matches the user's wording.
- The negative constraints exclude watermarks, unrelated people, identity drift, generic scrapbook clutter, and heavy sepia.
- The user has seen the exact current prompt and explicitly approved it.
- The execution tool can receive every reference the approved prompt claims to use.

Do not generate when any of these checks fail.

## Post-generation review

### Identity and anatomy

- The person remains recognizably the same individual.
- Apparent age, skin tone, facial proportions, hairstyle, and body proportions remain within the approved scope.
- Hands, fingers, arms, hat brims, bottles, straps, and other close foreground objects are anatomically plausible.
- No duplicate limbs, merged accessories, or unintended face appears.
- If foreground extension was selected, the body part or prop remains continuous across the torn boundary with no detached joint or duplicate underneath.
- If foreground extension was selected, the crossing maps one-to-one to visible source geometry and contains no added segment, added length, rescaling, altered perspective, or object geometry absent from the source.
- The extension does not resemble a pasted duplicate, repeated section, mismatched-scale sticker, or newly attached object part.
- If foreground extension was not selected, no unintended hand, limb, or prop has been pushed outside the photographic boundary.

### Scene and integration

- Route A keeps the original location and event recognizable.
- Route B reflects the supplied or described target scene.
- Route B does not reproduce people, text, logos, or watermarks from the scene reference.
- Perspective, scale, horizon, light direction, contact shadow, and reflected light are coherent.
- The subject appears physically present before the intentional paper-collage treatment is considered.

### Visual grammar

- One photo-led focal point dominates.
- The page reads as an archive or editorial artifact rather than a filtered photograph.
- At least one convincing torn-paper structure is present.
- At least one scene-specific transition connects photography to graphite, watercolor, contours, or halftone.
- Warm ivory and muted blue-gray dominate, with coral red used sparingly.
- Physical wear remains subtle and does not obscure the face.
- Decorative elements remain meaningful and restrained.

### Typography

- Prominent requested strings are readable and correctly spelled.
- No large gibberish competes with the subject.
- Metadata looks sparse and archival rather than like a dense infographic.

### Canvas geometry

- The final aspect ratio and orientation match the approved canvas.
- No unapproved crop, padding, rotation, stretching, or canvas expansion is present.
- A different pixel resolution is acceptable when the user did not specify exact dimensions.
- If the user specified exact width and height, the delivered file matches those dimensions.

## Delivery decision

Deliver when the result is coherent and limitations are minor. Mention minor text imperfections honestly.

Do not deliver an aspect-ratio or orientation mismatch as a minor limitation. If the canvas geometry differs, regenerate or request approval. Pixel-count differences are acceptable unless the user explicitly requested exact dimensions.

Do not silently spend another generation to fix subjective styling. Ask the user whether to refine identity, scene, layout, text, or texture. Retry without new approval only for a tool error or an obviously incomplete or corrupted image when the runtime normally permits it.
