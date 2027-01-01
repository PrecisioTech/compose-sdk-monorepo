# Compose SDK Monorepo

[Repository overview](docs/repository-card.svg) · [Code report card](docs/report-cards/overview.svg) · [Review notes](docs/report-cards/README.md)

Sisense Compose SDK lets you build queries, charts and filters in application code. You can define a chart from scratch, display an existing dashboard widget by ID or pass query results to your own visualization.

This repository contains 12 SDK packages for JavaScript and TypeScript. Start with the [local Hello World](./docs/hello-world.md) to run SDK code without a Sisense account or a dependency install. The [architecture guide](./docs/architecture.md) traces a query from the UI to the server and maps each package to its source.

## Choose a starting point

| Goal | Where to start |
| --- | --- |
| Build an app | [React](./docs-md/sdk/quickstart.md), [Angular](./docs-md/sdk/quickstart-angular.md) or [Vue](./docs-md/sdk/quickstart-vue.md) quickstart |
| Describe dimensions, measures and filters | [Data model guide](./docs-md/sdk/guides/data-model.md) |
| Generate a model from a Sisense data source | [CLI usage](./packages/sdk-cli/README.md) |
| Render a query result with another chart library | [External charts guide](./docs-md/sdk/guides/charts/guide-external-charts.md) |
| Find a published package | [Compose SDK packages on npm](https://www.npmjs.com/search?q=%40sisense%2Fsdk) |

To query a live server, you need a Sisense license and access to a Sisense instance running L2022.11 or newer. See [authentication and security](./docs-md/sdk/authentication-security.md) before connecting an app.

The [Sisense Developer Portal](https://sisense.dev) hosts the SDK documentation. You can also explore the [React and TypeScript demo](https://csdk-react.sisense.com/) and its [source code](https://github.com/sisense/compose-sdk-react-demo).

## Develop the SDK

The workspace pins Node.js 18.16.0 in [package.json](./package.json) and [.nvmrc](./.nvmrc). Use [Volta](https://docs.volta.sh/guide/getting-started) or `nvm` to select your Node.js version. [Yarn 3](https://github.com/yarnpkg/berry) manages [workspaces](https://yarnpkg.com/features/workspaces) and the [version plugin](https://yarnpkg.com/features/release-workflow) coordinates version changes.

From a new checkout, install the locked dependencies and build the packages in dependency order. The initial install and build can take several minutes.

```sh
git clone https://github.com/PrecisioTech/compose-sdk-monorepo.git
cd compose-sdk-monorepo
yarn install --immutable
yarn build
```

If the `yarn` command is unavailable, use the [bundled Yarn executable](./docs/hello-world.md) with Node.js.

## Explore local charts

Run Storybook from the repository root. The script starts the `@sisense/sdk-ui` workspace on port 6006.

```sh
yarn storybook
```

Open [Storybook](http://localhost:6006/) and select **Charts → Categorical → Pie → Pie**. This example uses rows defined in the [story file](./packages/sdk-ui/src/__stories__/pie-chart.stories.tsx) and works without a live Sisense instance.

For a focused check of the data package, run `yarn workspace @sisense/sdk-data test`. The private [e2e workspace](./e2e/README.md) contains separate Playwright component tests.

## Maintain the guides

The handwritten guides live in `docs/`, which is also the default output directory for TypeDoc. Use `yarn docs:gen --out ./build/api-docs` to keep generated HTML separate. The SDK tutorials and Markdown API reference live in [docs-md/sdk](./docs-md/sdk/).
