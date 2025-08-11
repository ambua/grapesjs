# TypeScript Declaration File Generation

This document explains how to generate triple-slash compatible `*.d.ts` type declaration files for the GrapesJS Core package using `dts-bundle-generator`.

## Prerequisites

- Node.js and pnpm installed
- Access to the project's root directory

## Installation

1. Navigate to the core package directory:
   ```bash
   cd packages/core
   ```

2. Install the required development dependency:
   ```bash
   pnpm add -D dts-bundle-generator
   ```

## Usage

1. Build the TypeScript project to generate declaration files:
   ```bash
   pnpm run ts:build
   ```

2. Generate the global type definitions bundle:
   ```bash
   pnpm run build:types-global
   ```

## What This Does

- `ts:build`: Compiles TypeScript files and generates individual `.d.ts` files
- `build:types-global`: Bundles all type definitions into a single global declaration file

The generated type definitions will be available in the `dist/grapesjs-global.d.ts` file.

## Troubleshooting

- If you encounter type errors, ensure all dependencies are properly installed
- Check the TypeScript configuration in `dts-bundle-generator.json` if the output doesn't match expectations or consult the [dts-bundle-generator documentation](https://github.com/timocov/dts-bundle-generator/blob/master/src/config-file/README.md)