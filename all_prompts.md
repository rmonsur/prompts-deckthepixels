# Scholar & A Gentleman: prompts

Every Generative Fill prompt behind the Deck the Pixels entry, in the order I used them.
Model: Nano Banana Pro unless noted. Photoshop lists it as "Gemini 3 (with Nano Banana Pro)" in the Generative Fill model menu. It costs 40 credits per generation.
Status key:
- **Used**: the result is in the final card or the final sweater image.
- **Tried, hidden**: the result is still in the PSD, as a hidden layer, as a record of the process.

## Contents

1. Sweater master
2. Owl avatar
3. Set: snowy clearing
4. Dressing the owl: local fills (tried, hidden)
5. Dressing the owl: reference sheet (used)
6. Bonus card: the owl projecting pixels (used)

---

## 1. Sweater master

- **Status:** Used. This is the submitted sweater image.
- **File and layer:** `ScholarGentleman.psd`, layer `NB - sweater master`.
- **Canvas:** blank 2400x3000 document, whole canvas selected (Cmd+A).
- **Result:** worked on the first generation.

```json
{
  "task": "product photo of a single garment",
  "garment": {
    "base": "chunky hand-knitted cream crew-neck pullover, relaxed fit, ribbed collar, cuffs and hem",
    "yarn_and_texture": "every knit stitch reads as one square pixel: visible V-shaped stockinette stitches, slightly uneven hand-knit tension, soft wool fibre halo, light pilling on the elbows",
    "centre_poster": {
      "frame": "a dashed blue marching-ants selection rectangle with eight small black-outlined square handles at its corners and midpoints",
      "owl": "a frontal pixel owl in the style of an ancient Athenian silver coin: big round staring mustard eyes, compact grey-brown body, feathers in neat rows, perched on an open cream book",
      "ear_tufts": "two short upright feathered ear tufts in the same grey-brown as the head, each traced by a thin red vector path with bezier handle lines ending in small round dots; the tufts are feathers, not horns",
      "lamp": "a small brass oil lamp on the right corner of the book with a stepped mustard glow and a small brass jingle bell hanging from it",
      "olive": "an olive laurel branch with green leaves curving up the left side of the poster; always present",
      "sky": "a mustard crescent moon and three tiny square stars at the upper right",
      "guide": "a thin magenta guide line running horizontally through the owl's eyes"
    },
    "upper_left_chest": "a grey-and-white transparency checkerboard patch",
    "upper_right_chest": "a flat pixel-art cursor icon of an open-palm grab hand, white with a black pixel outline, knitted into the fabric like the other motifs, gripping and dragging a red knitted bauble, two short motion lines behind it; it is a flat knitted graphic, never a real or realistic hand, no skin, no fingernails",
    "text": "knitted black pixel capital letters in two centred lines under the poster: line one 'SCHOLAR &', line two 'A GENTLEMAN'",
    "colour_picker_band": "across the lower body above the ribbing, a knitted colour-palette panel: a dark charcoal rounded rectangle holding a grid of exactly two rows of ten square swatches with no gaps; top row ten Christmas greens running from darkest pine at the left to pale mint at the right; bottom row ten Christmas reds running from darkest burgundy at the left to pale pink at the right; a thin light-blue outline around the whole grid as if the palette is selected; to the left of the grid two overlapping round swatches, one red and one green; no words, no labels, no numbers anywhere in the panel",
    "hem": "a ruler with black tick marks knitted across the ribbed hem",
    "sleeve_on_viewers_left": "this is the wearer's right sleeve, on the LEFT side of the image: exactly ten small square tool tiles in ONE single vertical column, one tile wide, evenly spaced from shoulder to cuff; each tile knitted light grey with a thin black outline and one tiny black icon, top to bottom: arrow, dashed marquee rectangle, brush, pen, eraser, droplet, lasso, magnifier, hand, crop corners; below the column two overlapping colour squares, black over blue; never two columns, never loose icons without tiles",
    "sleeve_on_viewers_right": "this is the wearer's left sleeve, on the RIGHT side of the image: a stack of exactly five chunky layer slabs filling the sleeve width from shoulder to cuff, stacked like pancakes; each slab is a wide flat cushion shape with a gently wavy top edge, filled cream with a thick black yarn outline, overlapping the slab below; the fourth slab from the top is filled solid bright blue; solid slabs, never thin wavy lines, never zig-zags",
    "extras": "three red yarn pom-poms around the poster and scattered gold sequins",
    "colours": "cream, Christmas reds, Christmas greens, mustard, grey-brown, bright blue, light blue, magenta, light grey, charcoal, black"
  },
  "presentation": "worn by an invisible body, front view dead-on, full three-dimensional worn shape with natural drape and fabric tension across chest and shoulders; the ribbed crew collar holds its shape and its opening is an empty dark hollow showing the inside back of the sweater; sleeves hang straight down at the sides; no head, no neck, no hands, no mannequin, no hanger",
  "texture_priority": "the knit is the hero: every stitch sharp and countable, raised stitch relief, yarn fibre halo, fuzz on the pom-poms, sequins as tiny flat glints",
  "background": "plain flat light grey, evenly lit, no shadows, no props",
  "light": "soft even frontal studio light, true colours",
  "render": "photoreal knitwear, photographed not generated",
  "text_in_image": "only the knitted words 'SCHOLAR &' and 'A GENTLEMAN'; no labels, no logos, no brand names, no words in the palette panel",
  "output_aspect_ratio": "4:5"
}
```

## 2. Owl avatar

- **Status:** Used.
- **File and layer:** `avatar.psd`, generative layer above `photo (source)`. The photo stays hidden in the file.
- **Canvas:** 2400x3200, my photo placed in the top quarter, whole canvas selected.
- **Result:** worked on the first generation.

```json
{
  "task": "transform the person in the selected area into an owl character, keeping their identity",
  "character": "A cute, family-friendly stylized 3D feature-animation owl character who is clearly the person in the photo. Head: large and rounded, about one quarter of total body height, slightly wider than tall. Hair: thick near-black hair in sculpted clumps, short at the sides, swept up and back with volume on top, a few loose locks at the front, sitting on the head like real hair. Glasses: the person's own glasses; in run 17 these are bold black rectangular frames with slightly rounded corners and thick rims, sitting level across the face. Face: a cream facial disc framing large warm brown eyes with dark pupils and small white catchlights, thick dark brown brow feathers angled gently upward, a small hooked grey-brown beak, warm chocolate-brown feathers around the face and cheeks, a gentle closed-beak smile. Wing-hands: brown feathered hands with feather-tip fingers and a lighter cream underside. Render: soft matte surfaces, feathers grouped into smooth sculpted shapes, no pores, clean appealing silhouette.",
  "keep_from_canvas": "the exact glasses, hairstyle shape and colour, eye colour, head angle and expression from the existing photo",
  "build": "rounded, chubby cartoon proportions: total height about four heads; the torso is a soft egg shape slightly wider at the hips than the shoulders; short sturdy legs about one third of total height; sloping rounded shoulders; arms reach just below the hips",
  "wardrobe": {
    "shirt": "light-blue oxford-cloth button-down shirt with a visible fine weave, a neat spread collar sitting open at the top button, a row of small white buttons, long sleeves ending at the wrist, the hem untucked and resting just over the waistband",
    "jeans": "straight-leg mid-blue denim jeans with a slightly faded wash, belt loops and front pockets visible, hems resting on the shoes",
    "shoes": "plain white low-top sneakers with white laces",
    "rules": "fully clothed, everyday and modest, no logos, no graphics"
  },
  "pose": "standing, body squared dead-on to camera, shoulders level, arms hanging straight down at the sides slightly away from the body with the wing-hands relaxed, feet parallel and slightly apart, head level, eyes to camera, gentle closed-beak smile",
  "framing": "vertical full body, from just above the hair down to the sneakers, the figure centred and filling about 85 percent of the frame height, both arms and both feet fully visible, nothing cropped",
  "background": "plain flat light grey, evenly lit, only a very faint soft contact shadow under the shoes",
  "light": "soft even frontal studio light, no hard shadows, true colours",
  "render": "stylized 3D feature-animation character, cute and appealing, suitable for all ages; no human anatomy, no skin, no muscular or curvy body shape",
  "output_aspect_ratio": "3:4"
}
```

## 3. Set: snowy clearing

- **Status:** Used.
- **File and layer:** `card.psd`, layer `NB - set / clearing`. It is clipped to the `window` shape and has a Blur Gallery smart filter.
- **Canvas:** blank 2500x3500 card, whole canvas selected.
- **Result:** worked on the first generation.

```json
{
  "task": "empty environment for a holiday card",
  "location": "A small snowy pine-forest clearing at blue hour, young firs with snow on their branches, one fir wrapped in small warm round string lights, a wooden sled leaning on a tree. Toward the outer edges the trees, snow and sky break into visible square pixels that grow larger further out, and at the far edges the world becomes a grey-and-white transparency checkerboard, as if the scene is still being painted. A few snowflakes are tiny perfect squares.",
  "camera": "eye level, medium-wide, the clearing centred, a clear flat patch of snow in the lower middle where a character will stand, nothing in front of it",
  "light": "cool blue dusk ambient, warm amber string-light glow from the left fir, the centre patch the brightest area",
  "mood": "calm, playful, wintry",
  "constraints": "unoccupied: no people, no animals, no footprints in the centre, no readable text, no logos",
  "output_aspect_ratio": "3:4"
}
```

## 4. Dressing the owl: local fills (tried, hidden)

First I warped the sweater onto the owl with Puppet Warp. Then I tried to blend the seams with small selections.
These results looked pasted on, or added extra owls and hands. Every layer is still in `card.psd`, hidden inside the `Hero` group.

### 4a. Shoulder and cuff blend

- **Status:** Tried, hidden.
- **Layer:** `NB - shoulder & cuff blend`.
- **Selection:** Quick Selection over the blue shirt at one shoulder.
- **Result:** added a second owl on the shoulder.

```json
{
  "task": "local blend: the owl is wearing the cream hand-knitted sweater",
  "instruction": "replace the light-blue shirt in the selected area with the same chunky cream hand-knitted sweater, continuing the existing knit over the shoulders and down into knitted sleeves that end in ribbed cream cuffs where the brown feathered wing-arms come out; match the existing stitch scale, yarn colour, lighting and shadows exactly; do not add any graphics, text or new patterns; do not change the owl's face, the sweater artwork or the snowy forest background",
  "light": "cool blue-hour ambient with a warm string-light accent from the left, matching the surrounding image"
}
```

### 4b. Fabric-only shoulder fill

- **Status:** Tried, hidden.
- **Layers:** `NB - shoulder blend R`, `NB - shoulder blend L`.
- **Model:** Nano Banana 2 for the cheaper test run (20 credits), then Nano Banana Pro.
- **Note:** I removed every mention of owls and feathers from the prompt, because those words made the model add birds.

```json
{
  "task": "fill the selected area with knitted fabric only",
  "material": "plain chunky cream hand-knitted wool, stockinette stitch, the same yarn colour, stitch size and fuzz as the knit right next to the selection",
  "form": "the shoulder and upper sleeve of a relaxed crew-neck pullover, soft natural folds, the knit rows curving gently over the shoulder and running down the sleeve",
  "edges": "blend seamlessly into the existing knit with no visible seam; where the selection meets the background, end in a clean soft garment edge",
  "light": "cool blue-hour light from above with a faint warm glow from the left, soft shadow under the shoulder",
  "keep": "undecorated fabric only: plain knit, nothing printed or stitched on it",
  "avoid": ["any graphics", "icons", "text", "creatures", "faces", "pom-poms", "blue fabric"]
}
```

### 4c. Re-render the whole torso as worn

- **Status:** Tried, hidden.
- **Layers:** `NB - worn sweater` and its unnamed retry.
- **Selection:** lasso around the torso and arms.
- **Result:** the collar came out hollow, and the sleeve graphics went flat like stickers.

```json
{
  "task": "re-render the selected area so the character is genuinely wearing this sweater",
  "keep_exactly": "the sweater artwork exactly as it is now and in the same place: the knitted text 'SCHOLAR &' / 'A GENTLEMAN', the pixel owl on the open book inside the dashed blue selection box with square handles, the grey checkerboard patch, the white pixel grab-hand cursor with the red bauble, the red pom-poms and gold sequins, the column of grey tool icons on the viewer's left, the stacked cream layer slabs with one blue slab on the viewer's right, the dark colour-picker band at the bottom",
  "change": "the sweater wraps the round body like a real worn garment: long knitted sleeves cover both arms completely, the arms hang relaxed at the sides inside the sleeves, natural folds at the elbows and under the arms, the knit curves around the chest and belly with soft shading toward the sides, the ribbed crew collar sits snugly around the neck with the light-blue shirt collar tips just visible above it",
  "light": "match the scene: cool blue-hour light, a warm string-light glow from the viewer's left, a soft shadow under the chin on the collar",
  "style": "same stylised 3D feature-animation render as the head above",
  "avoid": ["changing the face, beak or glasses", "new graphics or patterns", "extra characters or animals", "a second cursor or bauble", "garbled or changed text", "short sleeves", "bare arms or wings outside the sleeves", "a flat pasted-on look"]
}
```

Second version, with more detail on body shape:

```json
{
  "task": "re-render the selected area so the plump cartoon character is genuinely wearing this sweater",
  "keep_exactly": "the sweater artwork exactly as it is now and in the same place: the knitted text 'SCHOLAR &' / 'A GENTLEMAN', the pixel owl on the open book inside the dashed blue selection box, the grey checkerboard patch, the white pixel grab-hand cursor with the red bauble, the red pom-poms and gold sequins, the column of grey tool icons on the viewer's left, the stacked layer slabs with one blue slab on the viewer's right, the dark colour-picker band at the bottom",
  "neckline": "the character's brown feathered chest fills the collar opening completely; the ribbed crew collar hugs it snugly with no gap and no visible inside of the collar; only two small, neat light-blue shirt collar points show at the front just above the ribbing, scaled to the body",
  "body": "a short, round, chubby torso: the sweater bulges softly over a plump belly and rounds off at the sides like a cosy pullover on a stout character, not a long flat rectangle",
  "sleeves": "long knitted sleeves cover both arms completely, arms hanging relaxed close to the body, soft folds at the elbows and under the arms",
  "light": "cool blue-hour light with a warm string-light glow from the viewer's left, a soft shadow from the chin onto the collar",
  "style": "the same stylised 3D feature-animation render as the head above",
  "background": "keep the background exactly as it is: blurred snowy forest and the grey-and-white checkerboard at the edges",
  "avoid": ["an empty or hollow collar", "an oversized shirt collar", "a long rectangular torso", "bare arms or wings outside the sleeves", "changing the face or glasses", "new graphics", "extra characters", "garbled text", "a brighter smoother background patch"]
}
```

### 4d. Sleeve re-knit

- **Status:** Tried, hidden.
- **Layers:** the two `"task": "re-knit ..."` generative layers.
- **Result:** the sleeve graphics would not follow the folds. I stopped here and changed approach.

Both sleeves in one pass:

```json
{
  "task": "re-knit the graphics into the two selected sweater sleeves",
  "sleeve_on_viewers_left": "the same cream knitted sleeve with a single vertical column of small grey square tool-icon tiles knitted into it, running down the outer side of the sleeve and following its curve and folds, the tiles getting slightly narrower as they wrap around the arm",
  "sleeve_on_viewers_right": "the same cream knitted sleeve with five stacked chunky cream layer slabs outlined in black knitted into it, the fourth slab from the top bright blue, wrapping around the sleeve and following its curve and folds",
  "knit": "the graphics are part of the knit, the same stitch texture as the rest of the sweater, not printed patches",
  "sleeves": "long sleeves continue down to the bottom edge of the selection, relaxed folds at the elbow",
  "light": "match the rest of the sweater exactly",
  "avoid": ["flat stickers", "patches", "hands or feathers", "new graphics on the chest", "creatures", "text"]
}
```

Viewer's-left sleeve (tool icons):

```json
{
  "task": "re-knit the graphic into the selected sweater sleeve",
  "sleeve": "the same cream knitted sleeve with a single vertical column of small grey square tool-icon tiles knitted into it, running down the outer side of the sleeve, following its curve and folds, the tiles narrowing slightly as they wrap around the arm",
  "knit": "the graphic is part of the knit, the same stitch texture as the rest of the sweater, not a printed patch",
  "shape": "a long sleeve continuing to the bottom edge of the selection, relaxed folds at the elbow",
  "light": "match the rest of the sweater exactly",
  "avoid": ["flat stickers", "patches", "hands or feathers", "creatures", "text"]
}
```

Viewer's-right sleeve (layer slabs):

```json
{
  "task": "re-knit the graphic into the selected sweater sleeve",
  "sleeve": "the same cream knitted sleeve with five stacked chunky cream layer slabs outlined in black knitted into it, the fourth slab from the top bright blue, wrapping around the sleeve and following its curve and folds",
  "knit": "the graphic is part of the knit, the same stitch texture as the rest of the sweater, not a printed patch",
  "shape": "a long sleeve continuing to the bottom edge of the selection, relaxed folds at the elbow",
  "light": "match the rest of the sweater exactly",
  "avoid": ["flat stickers", "patches", "hands or feathers", "creatures", "text"]
}
```

Viewer's-right sleeve, retry with slab count and background rules:

```json
{
  "task": "re-knit the graphic into the selected sweater sleeve",
  "sleeve": "the same cream knitted long sleeve with exactly five stacked chunky cream layer slabs outlined in black knitted into it, the fourth slab from the top bright blue; the slabs sit inside the sleeve outline, wrap around the arm and follow its curve and folds, getting slightly narrower toward the cuff",
  "knit": "the graphic is part of the knit, the same stitch texture as the rest of the sweater, not a printed patch",
  "shape": "a long sleeve continuing to the bottom edge of the selection, relaxed folds at the elbow; outside the sleeve, the blurred snowy forest and grey checkerboard background continue unchanged",
  "light": "match the rest of the sweater exactly",
  "avoid": ["slabs hanging off the sleeve edge", "more than five slabs", "flat stickers", "patches", "creatures", "text"]
}
```

## 5. Dressing the owl: reference sheet (used)

Instead of repairing a composite, I gave the model both references at once.
I made a new 4800x3200 canvas with the owl on the left and the flat sweater on the right, selected the whole canvas, and asked for the character wearing the sweater.

### 5a. First reference-sheet prompt

- **Status:** Tried. It is a hidden generation in `owl-in-sweater.psd`.
- **Result:** the fit was close, but the sleeve graphics were missing and the neckline was too low.

```json
{
  "task": "combine the two references on this canvas into one new image",
  "reference_left": "the character: a cute stylised 3D owl with thick near-black swept-up hair, bold black rectangular glasses, cream facial disc, warm brown eyes, small grey hooked beak, chocolate-brown feathers, round chubby body",
  "reference_right": "the garment: this exact cream hand-knitted sweater",
  "output": "a single centred front-view portrait of that same owl character wearing that exact sweater, from the top of the hair to the hips, on a plain light grey background; the reference images are replaced, nothing else on the canvas",
  "fit": "the sweater is worn naturally on the plump round body: long sleeves cover the arms, arms relaxed at the sides, soft folds, the ribbed crew collar hugging the feathered chest with small light-blue shirt collar points just visible",
  "keep_exactly": "the owl's face, glasses and hair; every sweater graphic in its place: knitted text 'SCHOLAR &' / 'A GENTLEMAN', the pixel owl on the open book inside the dashed blue selection box, the checkerboard patch, the white pixel grab-hand cursor with the red bauble, red pom-poms, the grey tool icons on the viewer's left, the layer slabs with one blue slab on the viewer's right, the colour-picker band at the hem",
  "light": "soft studio light, gentle shadows, same 3D feature-animation render style",
  "avoid": ["two characters", "a separate floating sweater", "side-by-side layout", "changed or garbled text", "bare arms or wings outside the sleeves", "an empty collar"]
}
```

### 5b. Final reference-sheet prompt

- **Status:** Used. This is the owl on the card.
- **File and layer:** `owl-in-sweater.psd`, layer `NB - owl wearing sweater (reference sheet)`.
- **Result:** worked on the first generation.
- **Next step:** I cut the owl out with Object Selection and placed it in `card.psd` as the smart object `owl in sweater`.

```json
{
  "task": "combine the two references on this canvas: the character on the left wearing the exact sweater on the right",
  "character": "the owl on the left, unchanged: thick near-black swept-up hair, bold black rectangular glasses, cream facial disc, warm brown eyes, small grey hooked beak, chocolate-brown feathers, round chubby body",
  "framing": "a single front-view figure filling 90 percent of the left half of the canvas, from the top of the hair down to mid-thigh, large enough that every sweater detail is clearly readable",
  "fit": "the sweater is worn high and snug: the ribbed crew collar sits directly under the cream facial disc and covers the whole brown chest, with only two small light-blue shirt collar points visible just above the ribbing; the sweater covers the entire torso from neck to hips, the ruler-tick hem ribbing at the hips; long sleeves cover the arms completely down to ribbed cuffs, brown feathered wing-tips just showing at the cuffs",
  "pose": "arms hanging relaxed but slightly away from the body so the outer front of both sleeves faces the viewer",
  "sleeve_on_viewers_left": "knitted down the outer front of this sleeve, exactly as on the reference sweater: a column of grey square tool-icon tiles (arrow, marquee, brush, eyedropper, pencil, stamp, eraser, drop, type, lasso, zoom, hand, crop) with the black-and-blue colour swatch squares at the bottom, following the curve and folds of the sleeve",
  "sleeve_on_viewers_right": "knitted down the outer front of this sleeve, exactly as on the reference sweater: five stacked chunky cream layer slabs outlined in black, the fourth slab from the top bright blue, wrapping with the curve and folds of the sleeve",
  "chest_keep_exactly": "knitted text 'SCHOLAR &' / 'A GENTLEMAN', the pixel owl on the open book inside the dashed blue selection box, the grey checkerboard patch, the white pixel grab-hand cursor with the red bauble, red pom-poms, gold sequins, the colour-picker band of greens over reds",
  "light": "soft studio light, gentle shadows, the same stylised 3D feature-animation render",
  "background": "plain light grey",
  "avoid": ["plain undecorated sleeves", "a low neckline showing the brown chest", "jeans or shoes in frame", "two owls", "changed or garbled text", "sleeve graphics swapped between sides"]
}
```

## 6. Bonus card: the owl projecting pixels (used, gallery image)

- **Status:** Used. This is the extra image in the project gallery, made in the last minutes before the deadline.
- **Technique:** the same reference-sheet trick as section 5, with the finished card as the reference instead of the owl and the sweater.
- **Canvas:** 5000x3500, background `#F2EDE3`. The finished card sits on the left half; only the empty right half is selected.
- **Result:** worked on the first generation. I cropped the right half and exported it as a JPG.

```json
{
  "task": "in the selected empty right half, make a second holiday card in the exact same design as the card on the left",
  "keep_exactly": "the same owl character: same face, glasses, swept black hair, brown feathers, the same cream pixel-knit sweater with every motif in place (selection box around the pixel owl, 'SCHOLAR & A GENTLEMAN', grab-hand cursor with red bauble, tool-icon column on the viewer's left sleeve, five layer slabs with the 4th blue on the viewer's right sleeve, colour-picker band, light-blue shirt collar)",
  "layout": "same Swiss layout: off-white paper, a bold black sans-serif headline at the top, a rectangular image window below it, the owl's hair breaking out of the top of the window, a small footer line in black caps",
  "headline": "HAPPY HOLIDAYS",
  "footer_left": "CHRISTMAS 2026",
  "footer_right": "LAYER 02 / HOLIDAY",
  "action": "the owl stands three-quarter to camera at a small retro computer, one wing-hand on the keyboard, the other raised; from the screen a beam of light projects glowing square pixels out into the snowy clearing, and where the pixels land they build snow-covered firs and falling square snowflakes",
  "scene": "the same snowy pine clearing at blue hour, warm string lights on one fir, edges dissolving into square pixels and a grey-and-white transparency checkerboard",
  "light": "cool blue dusk ambient, the warm glow of the screen lighting the owl's face and sweater from below, the same stylised 3D feature-animation render as the left card",
  "avoid": ["changing the owl's face, glasses or hair", "changing or dropping sweater motifs", "swapped sleeve graphics", "a second owl", "garbled text", "a real human hand", "anything on the left half"]
}
```

---

## After the prompts: Photoshop finishing

No more AI after this point. Everything else on the card was done by hand in Photoshop.
- **Window and breakout:** a shape-layer window with the set clipped to it. The `Hero` group has a mask cut on a guide at Y 3340, so the hair breaks out over the paper.
- **Depth:** a Blur Gallery smart filter with a painted filter mask.
- **Owl light match:** clipped to the owl: Curves (white point 255 to 245), a Photo Filter (Cooling 82, 15%) and a warm rim layer in Screen mode (#FFB25C).
- **Drop shadow:** on `Hero`. Multiply, #1B2233, 28%, angle 120, distance 18, size 70.
- **Grade group:** Curves, Color Balance and Vibrance across the whole card.
- **Type:** the headline and footer are live type.