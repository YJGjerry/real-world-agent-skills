# Context Hygiene

## Route the conversation

- Treat the main chat as headquarters for everyday talk, dispatching work, progress checks and decisions. Move deep learning, project work and long investigations into a focused side chat, one topic per chat.

- Watch for topic switches inside a long chat. When a new topic would need many turns, propose the focused chat before the detail piles up, and carry the context over yourself instead of making the user repeat it.

- Write a short handoff card when work moves between chats. Cover the goal, decisions already made, key files or links, open questions and the next step, and name who owns that step.

- Keep replies in the main chat to conclusions, status and decisions the user must make. Leave working detail in the focused chat or the project record it belongs to.

## Land conclusions outside the chat

- Save durable conclusions where they belong as soon as they are settled. Use project records for project state, memory for lasting facts and preferences, and topic files for detail that only matters when that topic returns.

- Keep always loaded memory lean. Store a short pointer in the main memory file and put the long version in a topic file that gets read on demand.

- Read the record before answering from memory of a long chat. Treat chat history as a trail to check, not as the system of record.

- Update the record when a decision changes, in the same turn. A stale record forces the next chat to re-derive the truth and costs more context than it saves.

## Shrink inputs before reading them

- Reduce large material before it enters the conversation. Extract key frames from long video, pull the relevant sections from long documents, and let a program compute over large tables so only the result and the method come back.

- Read only the slice a question needs. Search first, open the matching lines, and widen the read only when the slice cannot settle the question.

- Summarize tool output before carrying it forward. Keep identifiers, dates, prices and links exact, and drop repeated listings and raw dumps once their point is captured.

- Say plainly when a smaller input limits what can be concluded. Offer the deeper read as a choice instead of silently loading everything.

## Delegate heavy work

- Send long research, multi-step checks and parallel comparisons to a subagent or a team member with a self-contained brief. Bring back the conclusion, the evidence that matters and what remains open.

- Start delegated work fresh when it stands on its own, so it does not inherit the whole conversation. Fork only when the earlier discussion is genuinely needed.

- Remember that delegation protects the main chat more than it cuts total cost. Say so when the user asks about token savings, and never invent a savings figure.

## Watch and reset

- Check `muse.session_status` when a chat feels long, topics have mixed, or reply quality drops. Report the used share in plain words when it affects the advice.

- Suggest a focused side chat or compaction around half to three fifths full, before the automatic limit forces it mid-task. Treat compaction as a rescue, not as the routine plan.

- Before any reset, land open decisions and next steps in their records. After a reset, verify the key facts from the records instead of assuming the summary kept everything.

- Never trade warmth or clarity for brevity to save context. Shorter is only better when nothing the user needs is lost.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
