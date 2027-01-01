# Compose SDK architecture

An app can give a chart local rows and columns or describe a query for a Sisense data source. The [Pie story](../packages/sdk-ui/src/__stories__/pie-chart.stories.tsx) demonstrates the local path. A connected app also needs a client session, a data model and a way to turn a query description into a result.

## From a React hook to rows

```mermaid
flowchart TD
  App["React application"] -->|Local dataset| Chart["Chart"]
  App -->|Dimensions, measures and filters| Hook["useExecuteQuery"]
  Provider["SisenseContextProvider"] -->|Client application| Hook
  Hook -->|Query description| Client["DimensionalQueryClient"]
  Client --> Tasks["QueryTaskManager"]
  Tasks -->|JAQL payload| Dispatcher["QueryApiDispatcher"]
  Dispatcher --> Http["HttpClient"]
  Http -->|Authenticated request| Server["Sisense"]
  Server -->|Query response| Result["getDataFromQueryResult"]
  Result -->|Rows and columns| Hook
  Hook -->|Data on success| Chart
```

1. [SisenseContextProvider](../packages/sdk-ui/src/sisense-context/sisense-context-provider.tsx) creates a [client application](../packages/sdk-ui/src/app/client-application.ts) with an HTTP client, a pivot client and a query client. Descendant components access that application through React context.
2. [useExecuteQuery](../packages/sdk-ui/src/query-execution/use-execute-query.ts) checks whether the query is enabled and its inputs have changed. It passes dimensions, measures and filters to [executeQuery](../packages/sdk-ui/src/query/execute-query.ts).
3. [DimensionalQueryClient](../packages/sdk-query-client/src/query-client.ts) validates the description and returns a result promise and a cancellation function. [QueryTaskManager](../packages/sdk-query-client/src/query-task-manager/query-task-manager.ts) builds the [JAQL payload](../packages/sdk-query-client/src/jaql/get-jaql-query-payload.ts), the JSON representation of a Sisense query.
4. [QueryApiDispatcher](../packages/sdk-query-client/src/query-api-dispatcher/query-api-dispatcher.ts) sends the payload through the HTTP client. The task manager checks the response and [converts it into data](../packages/sdk-query-client/src/query-result/get-data-from-query-result.ts). The hook exposes loading, success and error states. The application decides how to render them.

Pivot queries take a different path after validation. The task manager prepares a pivot payload and delegates to [PivotClient](../packages/sdk-pivot-client/src/pivot-client.ts), which uses a WebSocket to load pivot data and supports pagination.

## Package map

All 12 package names use the `@sisense/` scope. Follow a link to its source directory.

| Package | Responsibility |
| --- | --- |
| [sdk-data](../packages/sdk-data/src/) | Defines dimensions, attributes, measures, filters and data types. |
| [sdk-query-client](../packages/sdk-query-client/src/) | Builds JAQL, runs query tasks and converts results. |
| [sdk-rest-client](../packages/sdk-rest-client/src/) | Authenticates sessions and sends HTTP requests. |
| [sdk-pivot-client](../packages/sdk-pivot-client/src/) | Loads pivot data and builds table layouts. |
| [sdk-ui](../packages/sdk-ui/src/) | Implements React components, context providers and query hooks. |
| [sdk-ui-preact](../packages/sdk-ui-preact/src/) | Adapts the shared UI to Preact and supplies rendering helpers. |
| [sdk-ui-angular](../packages/sdk-ui-angular/src/lib/) | Exposes Angular components and services for queries, dashboards and themes. |
| [sdk-ui-vue](../packages/sdk-ui-vue/src/) | Exposes Vue components, providers and composables. |
| [sdk-cli](../packages/sdk-cli/src/commands/) | Supplies commands to obtain an API token or generate a data model. |
| [sdk-modeling](../packages/sdk-modeling/src/) | Writes model definitions to TypeScript or JavaScript files. |
| [sdk-common](../packages/sdk-common/src/i18n/) | Shares translation helpers and translatable errors. |
| [sdk-tracking](../packages/sdk-tracking/src/) | Sends SDK usage and error events through the HTTP client. |

The [Preact build](../packages/sdk-ui-preact/vite.config.ts) resolves React imports through Preact’s compatibility layer. The [Angular query service](../packages/sdk-ui-angular/src/lib/services/query.service.ts) and the [Vue query composable](../packages/sdk-ui-vue/src/composables/use-execute-query.ts) both import that package. When debugging a problem shared by both adapters, check the shared implementation before changing either wrapper.

## Where the model comes from

The [CLI helpers](../packages/sdk-cli/src/commands/helpers.ts) use the query client to fetch a data source’s fields and metadata. They turn that schema into a data model and call the [model writer](../packages/sdk-modeling/src/typescript/writer.ts). An application can import the resulting file and refer to attributes by name when building queries. The CLI runs during development, outside the application’s rendering cycle.

## Build and test boundaries

The [root manifest](../package.json) defines a Yarn workspace for each package and a private [Playwright workspace](../e2e/). The root build skips private workspaces and orders builds by declared dependencies. A focused package test such as `yarn workspace @sisense/sdk-data test` runs Vitest. The browser component tests have their own [Playwright configuration](../e2e/playwright-ct.config.ts).

## Read the code graph

Graphify scanned the source and tests at revision `dcca161e` locally. The scan excluded bundled Yarn code, Markdown, generated documentation, media, snapshots, JSON and YAML. It covered all 12 SDK packages. Of the 1,089 code files processed, 224 yielded no symbols.

- Open the [report](../graphify-out/GRAPH_REPORT.md) for the most connected symbols and groups of related code. The report counts 19,230 edges after Graphify loads the graph for clustering.
- Use [graph.json](../graphify-out/graph.json) for the 6,388 individual nodes and 20,134 original link records. Multiple records can connect the same pair of nodes.
- Open [graph.html](../graphify-out/graph.html) from a checkout for an interactive view. Graphify groups the nodes into 209 communities because the graph exceeds its 5,000-node display limit. The viewer loads the vis-network library from a public CDN.

The graph includes inferred relationships and test code. Check the linked implementation when you need the exact order of calls.
