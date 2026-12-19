# Agent adapters

The existing canonical catalog is .agents/skills. Do not create another duplicate skill tree.

- OpenCode: project-level .agents/skills is a discovery location. Open the intended workspace/project and verify the available skills from the agent. Existing opencode.json remains untouched.
- Codex: use project AGENTS.md as the entry point; locate relevant skill files through supported discovery or read paths explicitly where necessary.
- Claude Code / Cursor / Gemini: use each tool's supported project instructions mechanism; opt in manually and point to the same workspace. Do not overwrite global rules.
- Web chat and remote models: only provide relevant approved context, not the full workspace; file access depends on the host.

For the workspace root, optionally install the small AGENTS.md bootstrap using the installer -EnableWorkspaceBoot switch. For unrelated projects outside that root, explicitly configure the intended tool/project; the shared folder is not automatically visible everywhere.
