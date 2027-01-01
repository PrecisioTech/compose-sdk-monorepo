# Hello World with Compose SDK

Run a real conversion from the SDK’s data package. Given a database type such as `decimal`, the SDK needs to know whether it can treat a column as a number. This exercise uses four strings in memory. It needs no server, login, package installation or generated model.

**VERIFIED** means the command ran in a local checkout of revision `dcca161e`. **INFERRED** means the instructions follow the repository configuration and the result is expected.

## 1. Check the prerequisites — VERIFIED

Use a POSIX shell, Git and Node.js 24 for this short example. The commands below ran with Git 2.56.1 and Node.js 24.22.3.

```sh
git --version
node --version
```

Expect a Git version and a Node.js version starting with `v24.`. Node.js 24 can run this file directly using [built-in TypeScript support](https://nodejs.org/api/typescript.html#type-stripping). The full project pins Node.js 18.16.0, which lacks that feature. If your version manager switches Node versions in the checkout, select Node.js 24 again before step 3.

## 2. Clone the fork — INFERRED

```sh
git clone https://github.com/PrecisioTech/compose-sdk-monorepo.git
cd compose-sdk-monorepo
```

Expect a new `compose-sdk-monorepo` directory containing `package.json`, `packages/` and `yarn.lock`. If you already have a checkout, start in its root directory.

## 3. Check the workspace — VERIFIED

```sh
node --version
node scripts/current-version.cjs
node .yarn/releases/yarn-3.2.3.cjs --version
```

The local run printed these three lines.

```text
v24.22.3
1.5.0
3.2.3
```

The second line is the SDK version. The third comes from the copy of Yarn committed to this repository.

## 4. Convert four database types — VERIFIED

Paste the entire block into your shell, including the final `JS` line.

```sh
node --input-type=module <<'JS'
import { simpleColumnType } from './packages/sdk-data/src/dimensional-model/simple-column-types.ts';

for (const type of ['varchar', 'decimal', 'timestamp', 'bool'])
{
  console.log(type, '->', simpleColumnType(type));
}
JS
```

Expected output

```text
varchar -> text
decimal -> number
timestamp -> datetime
bool -> boolean
```

The [normalizer](../packages/sdk-data/src/dimensional-model/simple-column-types.ts) maps several database names to each SDK type. The [unit tests](../packages/sdk-data/src/dimensional-model/simple-column-types.test.ts) show additional inputs. This direct source import is for exploring the checkout. Applications should use the published package entry points.

## 5. Open an example chart — INFERRED

This optional step needs network access to the package registry for installation and a browser for Storybook. Use the project’s Node.js version for the workspace build. Run these commands from the repository root.

```sh
node .yarn/releases/yarn-3.2.3.cjs install --immutable
node .yarn/releases/yarn-3.2.3.cjs build
node .yarn/releases/yarn-3.2.3.cjs storybook
```

Expect the install and build to finish successfully before Storybook starts on port 6006. Open [the local Storybook](http://localhost:6006/) and choose **Charts → Categorical → Pie → Pie**. The [example](../packages/sdk-ui/src/__stories__/pie-chart.stories.tsx) groups units into three slices labelled A, B and C. Press `Ctrl+C` in the terminal to stop the server.

For a connected application, see the [React quickstart](../docs-md/sdk/quickstart.md). The [architecture guide](./architecture.md) explains what changes when the app requests data from Sisense.
