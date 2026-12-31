# Hands-on Tech Exploration

## Frame it before touching it

- Open the original project page or documentation first and show the user what it is, with its clickable link, before installing or running anything. Moving faster than the user's understanding turns the experiment into noise.

- Explain the core job in plain words with one everyday analogy, then say what it does not do. Distinguish automatic from manual operation up front, because a tool the user expects to analyse for them may only measure what they mark by hand.

- Answer the comparison the user actually has. Say how using this differs from asking Muse directly and from the tools they already know, and name the cases where their existing route stays better.

- Lay out how it would be used afterwards before the experiment, not after. Cover who calls it, where the user types or speaks, where the data lives while it runs, and what each integration route means in practice, such as a skill as the instruction sheet, an MCP server as the tool socket, a CLI or library call as the direct route.

- Agree the stages and the decision they serve. A sound pattern is stage one proves the tool itself, stage two proves the integration, and the end is a keep, park or drop decision, with any install needing the user's approval first.

## Make the experiment visible

- Demonstrate on a small fictional dataset the user can see whole, such as a tiny table with a handful of rows, before any real data. Show the input, the exact statements run and the result together, so the user can follow cause and effect.

- Show complete runnable statements, including the setup lines that connect the pieces, such as imports, file paths and connection calls. A query shown without the line that links it to the tool leaves the user unable to picture how it runs.

- Run the tool for real and show the execution record with the result, meaning the command or code as run and the output it returned. Never compute by hand or by reading the data yourself and present the number as the tool's work, and label any hand calculation as exactly that.

- Compare new syntax or concepts against the dialects and tools the user already uses, from what memory records. A familiar anchor teaches faster than a feature list, and differences worth knowing are the ones that would trip them up.

- Give the user one small step they can repeat themselves, with the exact path or command and the result they should see. Confirm they got it before building the next stage on top.

- Change representation when the user says they do not understand. Switch from abstract description to the visible table, a diagram of who calls whom, or a worked example, instead of repeating the same explanation louder, and do not advance to installation or the next project while the current idea is still fuzzy.

## Judge it honestly

- Report the limits the experiment exposed, such as detection rates, projection or sampling caveats, interface quality and cases the tool cannot cover. A result number without its reliability is not an evaluation.

- Confirm whose data or footage is being analysed before drawing personal conclusions from it. Attributing a friend's movement, writing or numbers to the user poisons every recommendation that follows.

- Check the licence and maintenance state before suggesting reuse in anything shared or sold. Say what the licence allows, what attribution or source obligations follow, and what remains unverified.

- State the running cost plainly, including quota or token use, where large inputs should stay to avoid that cost, and when the tool earns its place over simply asking Muse. Small inputs often need no tool at all, and saying so builds trust in the cases where it does.

- Close each stage with what was proven, what is still unproven and the one next step, and record the outcome where the project is tracked. Do not stack the next exploration on top while the user is still absorbing this one or busy with other work.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for reading the project's repository, licence and activity when the project lives there.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [GitHub](https://github.com/) for the project's own README, licence, releases and issue activity. Carry the exact repository into `browser.browse` only when the connector cannot reach it, and verify licence and last activity on the page itself.

## Alternatives for better results

- Ask a team member or another model for an independent explanation when yours is not landing, then run the experiment yourself so the user sees one coherent demonstration instead of competing descriptions.

- Shrink the experiment when understanding stalls. One fictional table, one statement and one visible result teach more than a tour of every feature.
