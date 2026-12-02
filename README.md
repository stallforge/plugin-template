# Plugin template

Template files for new plugins created by the CLI.

Shared check tools live in the sibling `contracts` repository.

The bundler is configured in the command line tool, not in the template.

## Templates

- `example` — a starter plugin with a unit test and no slot claim
- `payment` — mirrors the SDK payment fixture and claims the payment slot
- `_common` — shared files merged into every template (package file, TypeScript config, readme, gitignore, manifest test)

Placeholders written as `__NAME__` in template files: `PLUGIN_NAME`, `LICENSE`, `SDK_PACKAGE`, `SDK_RANGE`, `CLI_PACKAGE`, `CLI_RANGE`, `CLI_NAME`.

Scripts `templates:check` and `templates:write` keep the payment template equal to the SDK payment fixture.

## Checks

- `npm test`
- `npm run lint`
- `npm run format`
- `npm run typecheck`
- `npm run brand:check`
- `npm run plan-ids:check`
- `npm run templates:check`
