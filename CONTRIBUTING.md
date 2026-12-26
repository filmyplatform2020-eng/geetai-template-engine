# Contributing

Thank you for considering a contribution to GeetAI Template Engine.

## Development Setup

```bash
git clone https://github.com/filmyplatform2020-eng/geetai-template-engine.git
cd geetai-template-engine
npm install
npm run dev
```

## Before You Start

- Search existing issues and pull requests to avoid duplicate work.
- For substantial changes, open an issue first to discuss the proposed approach.
- Do not include credentials, API keys, private customer data, or production secrets in commits or issue reports.
- Keep changes focused and explain user-visible effects.

## Code Standards

### Architecture

- Preserve the unidirectional dependency structure documented in [ARCHITECTURE.md](./ARCHITECTURE.md).
- Avoid circular imports.
- Keep engine modules independent of UI components.
- Reuse the shared product types rather than introducing duplicate definitions.
- Maintain the separation between server-side data access and client-side interactivity.

### TypeScript

- Keep strict type checking enabled.
- Avoid `any`; prefer `unknown` with explicit type guards.
- Avoid type assertions unless they are justified.
- Run `npm run typecheck` before submitting.

### Naming and Styling

- Use `kebab-case.ts` for utility files and `PascalCase.tsx` for React components.
- Use PascalCase for components and types, camelCase for functions, and descriptive constant names.
- Use the existing Tailwind and theme-token conventions.
- Avoid hard-coded theme values when a theme token exists.

## Tests and Quality Checks

Run the relevant checks before opening a pull request:

```bash
npm run lint
npm run typecheck
npm run test:run
npm run build
```

For UI changes, also run the applicable Playwright tests:

```bash
npx playwright install chromium
npm run test:e2e
```

If a check cannot be run, state that clearly in the pull request and include the reason.

## Pull Request Process

1. Create a focused branch from `main`.
2. Make the smallest coherent change.
3. Add or update tests and documentation where appropriate.
4. Run the relevant quality checks.
5. Open a pull request against `main`.
6. Describe the problem, the implementation, testing performed, and any configuration changes.
7. Link related issues and include screenshots for visible UI changes when useful.

A maintainer may request changes before merging.

## Reporting Bugs

Open a GitHub issue with:
- A clear, descriptive title.
- Steps to reproduce the problem.
- Expected and actual behavior.
- Relevant logs with secrets removed.
- Environment details such as Node.js and browser versions.

## Security Issues

Do not disclose vulnerabilities in public issues or pull requests. Follow [SECURITY.md](./SECURITY.md).

## License

By submitting a contribution, you agree that your contribution is provided under the MIT License that applies to this repository.
