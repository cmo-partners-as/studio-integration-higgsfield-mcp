# Agent guide: AI product ad videos with Higgsfield MCP

Use this when a person asks for an AI video ad with a person and a real product in the frame (vertical 9:16, 5 to 15 seconds, for Reels, Stories or Meta ads). It assumes the official Higgsfield MCP server is connected (see README.md).

## Rules that save money

1. **Picture first, video second.** Never start with a video. Make a storyboard sheet, check it, then draft, then final.
2. **Say the price before every paid generation** (use the cost estimate tools, for example the image and video estimate tools) and wait for a clear yes. A budget in the chat is not a limit the platform enforces.
3. **Look at every result yourself** before the next step. "Job completed" is not proof of quality.
4. If a call fails with a transport error, check the job list before you submit again. The first job may exist and cost credits.
5. Ask for the selected workspace and credit balance at the start of a session.

## Steps

0. **Brief.** One sentence: who, where, what they do with the product, one benefit. One video, one idea. Change one thing at a time between variants: hook, place or person.
1. **Product photos.** 3 to 5 sharp photos from different angles on a neutral background, no glare. Upload them with the upload tools (get an upload URL, PUT the file, confirm). Name the material in words (felt, wool, steel).
2. **Person (only for a series).** One portrait of a generated adult, 3:4, high resolution. Reuse the same image in every clip so the person stays the same. Never use a real person's face without written consent.
3. **Storyboard sheet.** One wide image (21:9, high resolution, high quality) with 4 vertical 9:16 frames. Give the product photos and the person as references, in that order, and say what each is ("Image 1 is the product, Image 2 is the person").
4. **Clean-up pass.** Run the sheet through a realistic image model with this instruction: keep exactly the framing, composition, layout, camera distances, poses, identity, body, product geometry and real label; change only micro-realism: natural skin and material texture, gentle daylight, fine sensor noise, an authentic phone photo, deep focus. Avoid waxy skin, beauty filters, oversaturation, HDR glow, oversharpening and cinematic blur. No added text or watermark.
5. **Check with your eyes** (required). Is the product the same shape, colour and details? Is the physics right (steam only after water hits something hot)? Any text, extra hands, mirrors, extra objects? If not clean, redo the frame. Do not go on.
6. **Draft video.** Reference-based video generation, draft mode (low resolution), 9:16, references: the clean sheet, the person, the product. Watch the whole clip; problems are most common between seconds 5 and 8.
7. **Final video.** Same request, pointing at the draft, at 720p for ads (1080p if needed). Choose audio on or off on purpose: off if you add music yourself, on if you want natural speech or sound.
8. **Edit.** Trim, add an end card with logo, price and call to action, add subtitles and music in a video editor (ffmpeg or a similar tool). Never ask the model to produce text.
9. **Quality check.** Contact sheet of frames, compare the product with the real photos, scan for flicker and black frames. Show the result to the person and wait for approval before it is published anywhere.

Tool and model names we used (they change; ask the MCP for the current list of models first): an image model for the storyboard sheet, a second image model for the clean-up pass, a portrait model for the person, and a video model with reference images and a draft mode. Saved characters and products ("elements") can be reused by id in prompts. Built-in workflows (UGC video, ad variants, product photoshoot) exist on the server; list them before you build your own.

## Writing the clip prompt

Use `prompts/clip-prompt-template.md`. The rules that matter most:

- Give every reference a role and say "do not use the image background".
- Say the product is an unchangeable source asset and list what must stay (shape, colour, material, details). Say explicitly what is NOT there (no buckle, no print), or the model adds it.
- Timecodes run in order without overlap, one main action per segment, 4 or 5 segments for 10 seconds. Write "Hard cut to." between segments.
- The first frame is already in motion. The hook happens in the first half second.
- Hands: one action per shot, say which hand does what. If hands break, use a medium shot instead of a close-up.
- Cause before effect. Steam appears after the water lands.
- Describe light as physics (source, direction, colour), not as "cinematic". For a phone look: smartphone realism, deep focus, no film grading.
- No text, logos, subtitles, mirrors, reflections or extra people. Put the forbidden things in one short line at the end; there is no separate negative prompt field.
- Keep key moments in the first 6 to 7 seconds so the end can be cut.
- No call to action inside the generation. Add it in the end card.

## Safe area for vertical video (1080 x 1920)

Keep logo, headline, price, call to action, address and subtitles inside: 270 px free at the top, 670 px free at the bottom (content ends at y = 1250), 90 px at the sides, and nothing important to the right of x = 920 between y = 1150 and 1600. Photos and backgrounds can fill the whole frame. Check frames with two lines drawn at y = 270 and y = 1250.

## Lessons from real runs

- Frames approved by the person, then video from a start frame and an end frame per part (5 to 6 seconds each), then joined, worked best.
- If the person in the frame is small, cut them out, redo them in high resolution from a close-up reference and paste them back with soft edges.
- Reference numbering can break when start and end frames are used. Describe references in words and fix clothing explicitly.
- Native speech was better than a separate voice tool. If words are wrong, clone the voice from the clip itself, generate the correct line with that voice, check it with a speech-to-text tool and replace the line. Try a few spellings for short words.
- Normalize loudness in two passes; one pass raised quiet pauses into noise. Do not use aggressive denoising.

## Rights and honesty

Commercial use is allowed on paid plans, outputs are not exclusive. Do not invent customer reviews or show real people who did not agree. Meta may add an "AI info" label to ads with photorealistic AI people.

Deploying results with CMO Studio: https://studio.cmopartners.co/templates/
