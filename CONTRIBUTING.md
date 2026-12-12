# Contributing to Polyphony

Thank you for your interest. Bug reports, ideas and pull requests are welcome.

## Before you start

- For a bug, open an issue with the bug report template: what you did, what you expected and what
  happened, with your versions.
- For a larger change, open an issue first so the approach can be agreed before you write code.

## Development

Requirements: Node.js 22.18 or newer and pnpm.

```bash
pnpm install
pnpm check
```

`pnpm check` runs the linter, the type check, the tests and the build, the same steps as CI.
`pnpm format` fixes formatting.

## Pull requests

- Keep each pull request to one focused change, with tests for new behaviour.
- Make sure `pnpm check` passes.
- Describe what changed and why; update the README when behaviour changes.

## License

By contributing, you agree that your contributions are licensed under the project's
[MIT License](LICENSE).
