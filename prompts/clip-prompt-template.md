# Clip prompt template (reference-based video, vertical)

Fill in the square brackets. Keep the labels; the model follows them.

```
Style & Mood: UGC phone aesthetic, [light: source, direction, colour], [SELFIE handheld | STATIC locked-off], social media vertical format.
Image 1 is the storyboard: follow its shots in order, do not copy panels frame for frame.
Image 2 defines the person: face, hair, body. Do not use the image background.
Image 3 defines the product: [material, colour, shape, key details]. Do not use the image background. The product is an unchangeable source asset.
Narrative Summary: [one sentence of what happens].
Cut 1 (0-2.5s) - [MEDIUM | CLOSE-UP], [point of view]: [one main action, which hand does what, 3 to 5 small movements, expression]. End state: [what is visible at the end]. Hard cut to.
Cut 2 (2.5-5s) - ... Hard cut to.
Cut 3 (5-7.5s) - ... Hard cut to.
Cut 4 (7.5-10s) - ...   (no "Hard cut to." after the last one)
Static Description: [place, materials, light, details of the surroundings].
Audio: ambience [...], sound effects [...], music (none)   or   silent
Maintain consistency: [product shape, colour, texture, details] identical in every cut; same face and hair in every cut. Realistic scale on the body.
Constraints: no text, no subtitles, no logos, no watermark, no mirrors or reflections, no phone visible, no extra people or objects, exactly two hands, [scene specific bans].
```

If your tool counts start and end frames as references, do not rely on "Image 1/2/3" numbers: describe each reference in words instead ("the storyboard sheet", "the person portrait", "the product photo").

Before you generate: say the price, wait for yes. After: look at the whole clip.
