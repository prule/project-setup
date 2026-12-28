# The Engineering Playbook

Welcome to our Engineering Playbook! 

This repository contains our comprehensive documentation for architecture choices, tooling, testing, and deployment strategies.

## 📖 Read the Book
The playbook is automatically generated into a beautiful, searchable site using MkDocs.

**[👉 View the Engineering Playbook Online](https://prule.github.io/project-setup/)**

## 🛠️ Running Locally
If you are contributing to the playbook and want to preview your changes locally before committing:

1. Install MkDocs and the Material theme, pinned in `requirements.txt` (requires Python 3; it uses a local `.venv`):
   ```bash
   ./run setup
   ```
2. Start the local server:
   ```bash
   ./run dev
   ```
3. Open `http://127.0.0.1:8000` in your browser.

## 🤖 AI Skills Installation

This repository isn't just a playbook of rules for human engineers to follow. It is an **Installable AI Plugin**. It contains custom AI skills that force your AI coding assistant to generate code adhering strictly to these playbook standards (e.g., using Hexagonal Architecture, HATEOAS, Expand and Contract migrations, etc.).

For a full list of the 9 available skills, see the [AI Skills Hub](https://prule.github.io/project-setup/AISkills/).

### 🚀 Installation (Claude Code)
**For every project at once (recommended):** install the skills into your personal `~/.claude/skills`, where Claude Code finds them in every repository. Re-run it to update them.

```bash
npx skills add prule/project-setup -g -a claude-code -y
```

**For one project, committed for the team:** copy the skills into the project's `.claude/skills` instead. Use this when teammates won't have the global install; the copies then need updating by hand.

```bash
npx github:prule/project-setup init
```

This will instantly copy the Playbook's AI instructions into your project's `.claude/skills` folder — the location Claude Code scans for project skills. Because these are now local files, your AI assistant will immediately adhere to our standards, and the rules will be committed to version control for the rest of your team to use!

Restart Claude Code after installing (or run `/skills`) so it picks up the new skills.

#### Other AI assistants
The installer also writes an **`AGENTS.md`** pointing at `.claude/skills/` (appending to yours if you already have one, rather than overwriting it). `AGENTS.md` is the cross-tool convention most coding agents read, so assistants other than Claude Code are directed to the same single copy of the skills. The skills are deliberately **not** duplicated into a second directory — one location stays authoritative and cannot drift.

### Installing in Claude (Claude Projects)
To use these playbook skills with Anthropic's web-based Claude:
1. Create a new **Project** in the Claude web interface.
2. Under **Project Knowledge**, upload the `SKILL.md` files from the `skills/` directory of this repository.
3. In the **Custom Instructions** for the project, add the following directive:
   > "When asked to perform a task matching one of the skills in the Project Knowledge, please read the corresponding SKILL.md file and follow its instructions exactly before writing any code."
4. You can now chat in your project, and Claude will reference our company's playbook rules when prompted!

### 📝 Claude Project Templates (Context Files)
To give Claude the perfect foundational knowledge when spinning up a new project, we have created standardized context files. You can find these inside the `templates/claude/` directory of this repository:
- `backend.md` (Kotlin/Spring Boot REST APIs)
- `frontend.md` (React/Vite with Local-First IndexedDB/Dexie)
- `monorepo.md` (Full-Stack with CI/CD & hooks)

Simply upload the relevant template into your Claude Project's Knowledge Base, or drop it into your repository as `AGENTS.md`, with a `CLAUDE.md` next to it that holds the one line `@AGENTS.md`.
