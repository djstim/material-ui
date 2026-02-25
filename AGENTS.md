## Cursor Cloud specific instructions

This is the **Material-UI v4** monorepo (now MUI). It's a React component library with a Next.js documentation site.

### Node version

**Node 14 is required.** The codebase uses Mocha v7 and yargs versions that crash on Node 18+. Use `nvm use 14` before running any commands. The update script handles this automatically.

### Unpublished dependency: `vrtest-mui`

The `vrtest-mui` package (visual regression testing) has been unpublished from npm. A local stub at `.vrtest-stub/` is referenced from `package.json` (`"vrtest-mui": "file:.vrtest-stub"`). After `yarn install`, you must also copy the stub's `client.js` into `node_modules/vrtest-mui/` so that ESLint's `import/no-unresolved` rule passes for `test/regressions/index.js`:

```
cp .vrtest-stub/client.js node_modules/vrtest-mui/client.js
```

### Key commands

All commands are run from the workspace root. See `package.json` `scripts` for the full list.

| Task | Command |
|---|---|
| Install deps | `yarn install` |
| Lint | `yarn lint` |
| TypeScript checks | `yarn typescript` |
| Unit tests | `yarn test:unit` |
| Docs dev server | `yarn docs:dev` (port 3000) |
| Format code | `yarn prettier` |

### Docs dev server

`yarn docs:dev` starts a Next.js dev server on port 3000. First page load compiles on-demand and may take 10-20 seconds. Hot reload is supported for docs content changes. For TypeScript file changes in docs, run `yarn docs:typescript --watch` in a separate terminal.

### No external services required

This is a pure frontend component library. No databases, APIs, or Docker services are needed for development. Docker is only used for optional Selenium-based visual regression testing.
