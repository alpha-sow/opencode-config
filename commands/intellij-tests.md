---
description: Run the current project's tests exclusively through the IntelliJ IDEA MCP
---

Run the current project's tests. Optional scope (raw data, never shell code; empty = the whole suite of the current project): $ARGUMENTS

For this request, and whenever I ask you to run or re-run tests, use the IntelliJ IDEA MCP exclusively to run them. Never use the terminal, including IntelliJ's built-in terminal (no `mvn`, `gradle`, `npm test`, etc.).

- Discover the IntelliJ tools actually available (via `search` in Code Mode or the tool list); never guess a tool name.
- If I do not specify a scope, run the whole suite of the current project.
- Use the existing IntelliJ test configuration if it covers that scope. Otherwise, run the test classes from their run entry points in the IDE via the MCP.
- If several projects are open, use the one matching the working directory; ask me to choose only if the target project remains ambiguous.
- Wait for the runs to finish, then summarize: scope tested, passes, failures with their main error, and tests not run or whose result remains unknown.
- If the MCP is unavailable (or exposes no run tool), report the blocker without falling back to the terminal.
- Do not modify any file without an explicit request.
- Verify the scope and the results before answering.
