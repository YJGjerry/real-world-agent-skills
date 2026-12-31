# Social Video from Photos or a Reference

## Align everything before the first generation

- Settle the whole specification in one pass before generating, because every extra version costs the user time and quota. Confirm the reference frames, the soundtrack, the duration, the aspect ratio, the opening hook, the payoff moment and the ending in a single short summary, and ask only for the pieces still missing.

- Confirm who appears in the footage before writing captions, narration or a summary about them. Footage the user sends may show a friend rather than the user, and a closing line cheering the wrong person by name reads as careless however good the edit is.

- Get the reference itself before recreating it. When the user sends a link you cannot open or hear, route that analysis to whoever can reach it under the team protocol, or ask for screenshots and a screen recording, and do not start generating from a guess at the soundtrack or structure.

- Pin the music down before the picture. Identify the exact track or the style the user wants, such as current pop and light rather than traditional orchestral, and check the choice with the user when it decides the feel of the clip. Prefer an original or clearly licensed track the user can post with, and say plainly when a generated imitation stands in for a named track rather than being that track.

- Match the clip length to the music the user supplied. Use the track once through and stop when it ends instead of looping it to fill a longer cut, and place the visual payoff on the beat it belongs to rather than a beat late.

## Check what motion you actually have

- Inspect every source file before promising an edit. Confirm whether each item arrived as a video clip, a live or dynamic photo with a motion segment, or a still image only.

- Treat a lost motion segment as a core downgrade, not a detail. When the user sent dynamic photos and only stills arrived, say so before building and name the routes that restore motion.

- Offer the real choices in one short question when the route changes the result. The choices are usually exporting the motion segment or clip from the phone, generating animated shots from the stills, or accepting a still photo montage.

- Never present a zoom or pan over stills as dynamic. Use that treatment only when the user picks a montage or a calm photo story on purpose.

## Build for motion first

- Put real subject and camera movement ahead of specifications. Resolution, bitrate and file size cannot rescue a clip whose action the user asked for is missing.

- Generate animated shots from the stills when the user wants action and no usable clips exist. Prompt each shot with one clear action, the camera move and the transition into the next shot, and keep faces, clothing and place recognizable from the source photo.

- Keep generated action plausible for the scene and honest in the report. Say which parts are AI generated motion rather than footage the user shot.

- Cut on the beat and keep the clip tight. A short social clip usually lands better at a few seconds per shot with one caption idea per shot than as an even slideshow.

- Keep one continuous camera direction through a reveal shot. Movement that slides forward then backward before the payoff reads as fake, so prompt and check for a single forward push that carries straight into the reveal.

- Reach the payoff fast and frame it as the reference does. Keep the build up short enough to hold attention, bring the key subject close enough to fill most of the frame at the reveal, then let the full scene open naturally with the proportions the reference shows instead of holding an extreme close up or a distant view.

- Stabilize without freezing or faking shake. The camera should stay smooth and keep moving, with no simulated handheld wobble and no segment that settles into a still image.

- Match the platform shape the user named, such as vertical 9:16, and use the highest clean resolution the sources support. Upscaling stills past their detail adds size without adding quality.

## Verify and hand over

- Probe the finished file for duration, dimensions, frame rate and both audio and video tracks, then sample frames densely across the whole timeline before delivery. Check captions, transitions and undistorted subjects, and catch a direction reversal, a long washed out segment, an ending that turns into a still image or a flashing picture, and a payoff that lands off the beat, fixing what you find before sending rather than after the user spots it.

- Remember that frame checks cannot prove the motion feels right. Deliver the clip for the user's verdict and do not declare it cool, finished or post ready on specifications alone.

- When the user wants maximum clarity, deliver a chat sized version plus a high resolution master, and state the generated source resolution honestly when the master is an upscale rather than native detail.

- Write the reusable prompt only after the user accepts the clip, unless they ask sooner. Format it as separate lines in reading order so it can be pasted into another tool, and add a shortened variant when the user plans to post it somewhere with a character limit.

- Report the route you took in plain words, including any source motion that was lost and any generated shots. Offer the one change most likely to matter, such as stronger action, a different track or a tighter cut.

- Stop after delivery when the user waves the clip off or goes quiet. Do not chase them about posting it or push another version they did not ask for.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Keep a project folder with the source photos, generated shots, music and assembly steps, and reuse it so a revision changes one shot instead of rebuilding the whole clip.

- When a source clip is too large to send, ask for a trimmed or compressed copy of the best few seconds rather than the whole file.
