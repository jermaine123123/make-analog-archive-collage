# Layout Templates

Choose one layout after inspecting the source image. Do not ask the user to choose unless they express a preference or two layouts are equally suitable.

Adapt every template to the source image's aspect ratio and orientation. Pixel resolution may vary; a template never authorizes changing the canvas geometry.

## Template 1: Cutout Poster

Use when the person has a large, readable face or upper body and can dominate the lower half of the page.

- Place the person across roughly the lower 45–60% of the page.
- Continue the original or target environment as graphite drawing and pale blue wash across the upper field.
- Add a muted blue-gray offset silhouette behind the cutout.
- Let one torn graph-paper or note-paper strip overlap the bottom edge.
- Place one short title beside the face and one metadata block near the bottom.

Best for selfies, smiling portraits, hats, handheld drinks, and strong foreground gestures.

Avoid when the full-body pose or background is essential.

## Template 2: Torn Window

Use when the subject extends an arm, bottle, bag, flower, or other prop toward the camera, or when the source has a strong side-entering photographic crop. Choosing this template does not automatically require a body part or prop to leave the photo.

- Let a large torn photo window enter from one side and occupy 60–75% of the page.
- Keep the opposite upper area open for title and location metadata.
- Keep the person and objects inside the torn window unless the source provides enough visible geometry for a faithful crossing.
- Allow one element to break outside only when the exact crossing portion is already visible at sufficient scale and can retain its original proportion, angle, foreshortening, scale, and vanishing direction without extrapolation.
- Otherwise keep the complete hand, limb, and prop inside the torn window and use paper backing, line art, watercolor, or halftone to create depth across the boundary.
- Add a narrow vertical issue/page strip along one outer margin.
- Continue the scene as a faint pencil sketch in the lower or side negative space.

Best for POV interaction and dimensional depth.

Avoid cutting through the face, neck, wrist, elbow, fingers, primary hand, or meaningful prop. Never invent a new pose, object segment, object length, hidden geometry, scale change, or perspective change solely to create an extension. Apply stricter source-geometry checks to boats, vehicles, roads, decks, docks, buildings, furniture, and other perspective-bearing elements; reject the crossing when their visible source extent is insufficient.

## Template 3: Annotated Field Note

Use when the photo already contains a strong central person and recognizable environment.

- Place a large central photo rectangle with one or more torn edges.
- Trace selected subject and landscape contours with loose graphite lines.
- Add one or two handwritten annotations with arrows in the upper negative space.
- Continue water, road, grass, clouds, or terrain into broad muted brush strokes outside the photo.
- Use monospaced roll/frame labels at opposite page edges.

Best for environmental portraits and full or three-quarter body compositions.

Avoid fake long handwritten paragraphs. Keep handwriting sparse and atmospheric.

## Template 4: Archive Specimen Board

Use when the scene contains a distinctive location, object, clothing item, or prop that can support a small visual catalog.

- Use a central dominant torn photo following the source orientation and occupying 45–60% of the canvas.
- Add one map or contour card, one or two line-art object studies, and one small halftone photo strip.
- Place a typewriter title block near the top.
- Use coordinates, reference numbers, or object labels as secondary information.
- Keep the central portrait dominant despite the surrounding modules.

Best for travel keepsakes, product-in-hand portraits, hats, shells, cameras, food, tickets, and landscape-specific objects.

Avoid turning the page into a dense infographic or equal-weight mood board.

## Automatic selection

Use this priority order:

1. Strong foreshortened foreground element with sufficient visible geometry and a clean silhouette → `torn-window`; choose extension only when existing source pixels support a one-to-one crossing with unchanged scale and perspective.
2. Large close-up face with lower-page crop → `cutout-poster`.
3. Environmental portrait with useful surrounding scene → `annotated-field-note`.
4. Distinctive object and location details with generous blank space → `archive-specimen-board`.

If none clearly dominates, use `annotated-field-note` as the safest default.
