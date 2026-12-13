<p align="center">
  <a href="https://etl.jrmc.dev/">
    <img src="./jrmc.svg" alt="JRMC logo" width="96" height="96">
  </a>
</p>

<h1 align="center">ETL for Node.js</h1>

<p align="center">
  Build ETL pipelines in Node.js to extract data from multiple sources, transform it, and load it into a database, file, or API.
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@jrmc/etl"><img src="https://img.shields.io/npm/v/@jrmc/etl" alt="npm version"></a>
  <a href="https://nodejs.org/"><img src="https://img.shields.io/node/v/@jrmc/etl" alt="Node.js version"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/npm/l/@jrmc/etl" alt="License"></a>
</p>

<p align="center">
  <a href="https://etl.jrmc.dev/">Documentation</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#agent-skill">Agent Skill</a>
</p>

**Extract (Source):**
This step involves collecting data from various sources, which may include databases, files (JSON, CSV, XLS, etc.), APIs, etc.

**Transform:**
The extracted data is often in different formats or does not meet the requirements of the target system. The transformation adjusts and formats the data to make it consistent and usable.
This may include data type conversion, data cleaning (removing duplicates, correcting errors), data enrichment, and applying business rules.

**Load (Destination):**
After transformation, the data is sent to the destination, such as a database, file, API, etc.
This step can be done incrementally (only adding new data) or by reloading the entire dataset.


## Installation

```sh
npm install @jrmc/etl
```

## Agent Skill

An [agent skill](https://etl.jrmc.dev/skills) is available for AI coding agents (Claude Code, Cursor, Codex, etc.):

```sh
npx skills add batosai/etl
```

## Run

```ts
import etl from '@jrmc/etl'

await etl.run({
  source: UserSource,
  transform: UserTransform, // optional
  destination: UserDestination,
})
```

view [Documentation](https://etl.jrmc.dev)