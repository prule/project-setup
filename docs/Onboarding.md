# Developer Onboarding (Day One)

Welcome to the team! This guide will get your local environment running quickly.

## 1. Prerequisites
Before pulling the code, ensure you have the following installed:
- **Node.js 24+** (Use `nvm` or `fnm` to manage versions).
- **Node and pnpm:** the versions in the project's `.node-version` and `package.json` `packageManager`. Install pnpm standalone (`curl -fsSL https://get.pnpm.io/install.sh | sh -`), never with npm.
- **Docker** (Docker Engine, OrbStack, or the team's dev VM) for the local PostgreSQL database and the Supabase stack.
- **Java 21+** (if working on the backend). Use SDKMAN to manage versions.

## 2. Secrets & Environment Variables
We do not commit secrets to Git.
1. Copy the template file: `cp .env.example .env`
2. Ask your team lead or check our secure vault (e.g., 1Password / AWS Secrets Manager) for the required local development keys.

## 3. Project Commands
Every project has a `./run` script at its root with the same tasks, whatever the stack:
- `./run setup` - Installs the pinned tools and dependencies and turns on the git hooks.
- `./run dev` - Starts the app locally.
- `./run build` - Builds what ships.
- `./run test` - Formats, lints and runs the unit tests.
- `./run verify` - The done-check that the pre-push hook and CI run.

Project-specific tasks, such as `./run mocks`, come after these. If you forget one, run `./run help`.
