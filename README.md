# AlgoKit Reference Implementations

A workspace for experimenting with reusable AlgoKit build, documentation, and release workflows.

The checked-in TypeScript reference package is nested under algokit-subscriber-ts-reference. This repository is a workflow integration fixture, rather than the upstream subscriber library.

## Start reading

- [`algokit-subscriber-ts-reference/algokit-subscriber-ts-reference/README.md`](algokit-subscriber-ts-reference/algokit-subscriber-ts-reference/README.md)
- [`algokit-subscriber-ts-reference/algokit-subscriber-ts-reference/src/index.ts`](algokit-subscriber-ts-reference/algokit-subscriber-ts-reference/src/index.ts)

## Development

Use Node.js and npm compatible with the versions recorded in the package manifest and lockfile. Each package is installed from its own directory.

The dependency manifest is [`algokit-subscriber-ts-reference/algokit-subscriber-ts-reference/package.json`](algokit-subscriber-ts-reference/algokit-subscriber-ts-reference/package.json). It does not define a complete development-server command. Install dependencies with `npm install` from its directory, then inspect the source entry point and configuration.
