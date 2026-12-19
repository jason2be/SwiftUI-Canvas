# Contributing

Thanks for helping with SwiftUI Canvas.

## Setup

Use Node.js 22.12 or newer (`package.json` `engines`).

```bash
npm install
npm run dev        # http://localhost:3000
```

## Checks

Run these before opening a pull request:

```bash
npm run typecheck
npm test
npm run build
npm run build:cli
npm run build:mcp
```

`npm test` already runs the typecheck first.

## Pull requests

- Keep each change focused.
- Add or update tests when behavior changes.
- Match the existing TypeScript style.
- Update `README.md` when a user-facing command, tool, or editor behavior changes.

The JSON document format is specified in [public/agent.md](public/agent.md). The HTML → document translator plan, including work that is still open, is in [docs/translator.md](docs/translator.md).

## License

By contributing, you agree that your contributions are licensed under the MIT License.
