# Visual Deliverable QA

## Fix the whole picture before building

- Write the acceptance list from the user's own requirements before the first build or revision. Include composition, relative sizes, identity labels, sign placement, styles, devices and interactions, and keep every item open until it is visibly met.

- Research proven references before the first build when the look itself is the risky part, such as character style, a themed scene or an animated room. Use `muse.skill_search` to find the image search skill, study examples that already work, and carry over their proportions, palette restraint and motion patterns instead of inventing a style blind.

- Settle the overall composition before fine tuning. Decide what fills the frame, what is the main area and what is secondary, and how much empty or dark space is acceptable, so later tweaks do not shrink the subject or invert the hierarchy.

- Make identity readable at a glance. Give each person, character or zone a distinct silhouette, color and label, and keep name tags visually different from the furniture or objects they label so they are not mistaken for extra objects.

- Change one coherent version at a time against the full list. A stream of single item tweaks that each break another item costs the user more rounds than one planned revision.

- Design each theme on its own terms when themes differ in mood. Recoloring one character or room for every theme usually fits none of them, so keep identity through labels and a small shared accent and let outfit, materials and lighting change with the theme, unless the user asks for one unified design.

- Stop after two consecutive style rejections from the user. Name what failed in the user's own terms, go back to references, and agree a new direction before rebuilding, because a third incremental guess burns another round and the user's patience with it.

## Inspect the rendered result, not the code

- Look at screenshots of the actual rendered result before delivery. A clean audit, no console errors and no overflow prove the page runs, not that it looks right.

- Check every surface the user will use. Cover desktop and phone widths, light and dark appearance, and each visual style or theme, because a fix verified on one surface often breaks another.

- Read every sign, label and name character by character in the screenshot. Confirm each one is complete, on the thing or floor it names, not partly hidden behind a tag, panel, character, logo or edge at any rotation, and on one line when it is meant to read as one line.

- Check occlusion and cropping explicitly. Heads, feet, stairs, logos and key objects stay visible in the default view, with no large black or empty block, no subject pushed to one side and no detail panel squeezing the scene by default.

- Check color separation and contrast in the render. Similar colors for neighboring items, a label blending into its background, or pale text on a light background in either appearance all count as defects, not taste.

- Judge characters against the scene, not in isolation. Faces and eyes stay fully visible, body size fits the furniture and room, colors sit inside the scene palette instead of shouting over it, and the variety the user asked for is actually present rather than every figure defaulting to the same look.

## Exercise the interactions

- Manipulate the result the way the user will. Rotate, pan, zoom, drag and scroll through the full range, and confirm the scale stays steady, movement is smooth, side views are reachable and nothing essential leaves the frame.

- Open and close every panel, drawer and detail view. Confirm it does not cover the item it describes, the scene makes room or the panel overlays without hiding the subject, and closing restores the full view.

- Watch animated scenes over time, not from one still frame. Capture a short sequence or observe a full activity cycle, and confirm figures face their direction of travel on the flat, on stairs and between areas, move through a meaningful range instead of shuffling in place, and never walk backwards facing the viewer.

- Check that live updates do not flicker or spam. Repeated join notices, flashing panels or a view that resets on every new message count as defects, and they only show up when real messages arrive during the check.

## Regress, then hand over for the user's verdict

- Treat a builder report that lists remaining visual defects as not passed, however it is labeled. Fix the listed defects or tell the user exactly what is still wrong, and never deliver that version as done.

- Recheck the whole acceptance list after every fix, including features the user already approved. A revision that restores an old layout, drops a sign or reopens a panel the user asked to keep closed is a regression, even when the new change itself works.

- Keep a short record of what was checked on which surface. When a defect is found, name which check missed it and add that check to the list before the next version.

- Use a rollback only as a stopgap. Say plainly that the requirements it sets aside stay open, name the next approach, and never present rolling back as abandoning the request or stopping for the day unless the user says so.

- Hand over as ready for the user's check, with what was verified and what could not be verified. Do not declare acceptance, closure or success on the user's behalf, and do not read a brief or ambiguous reaction as final approval of details they have not seen yet.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Show the user one composition sketch or screenshot for approval before detailed building when layout, proportions or identity design are the risky part. One early approval prevents a day of full rebuilds.

- Keep the last user approved version reachable until the new version passes the full list, so a failed revision never leaves the user worse off than before.
