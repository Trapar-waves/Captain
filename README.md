<p align="center">
  <img src="assets/readme/logo.svg" width="56" height="56" alt="Trapar Waves">
</p>

# @trapar-waves/captain

![npm version](https://img.shields.io/npm/v/@trapar-waves/captain)
![npm dm](https://img.shields.io/npm/dm/@trapar-waves/captain)
![License](https://img.shields.io/github/license/Trapar-waves/Captain)
![GitHub last commit](https://img.shields.io/github/last-commit/Trapar-waves/Captain)
![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/Trapar-waves/Captain/release.yml)
![Renovate](https://img.shields.io/badge/renovate-enabled-blue)

[中文](./readme/README-CN.md) | [日本語](./readme/README-JP.md) | [Русский язык](./readme/README-RU.md)

> Template registry that feeds the Trapar Waves CLI with every template's name and description.

![Captain](assets/readme/hero.svg)

![Features](assets/readme/headers/features.svg)

- **Centralized Template Registry:** Manages multiple project templates (CLI, React, Vue, LLM, etc.) from a single source of truth.
- **Pre-integrated Metadata:** Ships with built-in template metadata from official Trapar Waves template packages, ready to use out of the box.
- **Unified Template List:** Provides a consistent API (`createList`) for accessing and selecting templates programmatically.
- **Dual Module Support:** Supports both ESM and CommonJS module formats for maximum compatibility.
- **Type Safety:** Written in TypeScript with full type definitions exported for a reliable developer experience.
- **Lightweight:** Minimal dependencies (`destr`, `pkg-types`, `ufo`) with a small footprint.

![Tech Stack](assets/readme/headers/tech-stack.svg)

- **Language:** TypeScript
- **Build Tool:** Rslib (`@rslib/core`)
- **Runtime:** Node.js
- **Dependencies:** `destr` (safe JSON parsing), `pkg-types` (package.json utilities), `ufo` (URL utilities)
- **Linting:** ESLint with `@antfu/eslint-config`

See the [package.json](./package.json) for a full list of dependencies.

![Getting Started](assets/readme/headers/getting-started.svg)

### Prerequisites

- Node.js >= 24
- pnpm, npm, or bun

### Installation

Install the package as a dependency in your project:

```bash
pnpm add @trapar-waves/captain
```

### Usage

Import and use the template list in your project:

```ts
import { createList } from "@trapar-waves/captain";

console.log(createList);
// Outputs an array of template objects with name and description
```

![Project Structure](assets/readme/headers/project-structure.svg)

```
├── src/
│   ├── index.ts          # Entry point, re-exports public API
│   ├── create-list.ts    # Template list creation logic
│   └── package.ts        # Template package metadata definitions
├── dist/                 # Compiled output (ESM + CJS)
├── rslib.config.ts       # Rslib build configuration
├── eslint.config.js      # ESLint configuration
├── tsconfig.json         # TypeScript configuration
└── package.json          # Project dependencies and scripts
```

## 🧹 Checklist

- [ ] Update `name` and `description` in `package.json`
- [ ] Replace the page title and favicon
- [ ] Change the copyright holder in `LICENSE`
- [ ] Delete `release.yml` (it publishes to npm) and any `pages.yml` you do not need
- [ ] Set `BASE_PATH` when deploying under a sub-path
- [ ] Remove the demo data

## 🧭 Which template?

| Template | Description |
|---|---|
| `@trapar-waves/cli-template` | TypeScript CLI starter with tsup, consola, and picocolors — bundling, logging, and colorized output ready to go. |
| `@trapar-waves/vue-tailwind` | Minimal Vue 3 + Tailwind CSS 4 starter built on Rsbuild. |
| `@trapar-waves/llm-template` | LLM app starter with the Vercel AI SDK, Zod validation, and Vitest — typed, tested, and ready for production. |
| `@trapar-waves/react-antd-pro` | Enterprise React admin template with Ant Design Pro, TanStack Query, and Rsbuild. |
| `@trapar-waves/react-mantine-tailwind` | React template pairing Mantine components with Tailwind CSS utilities. |
| `@trapar-waves/react-tailwind` | Minimal React 19 + Tailwind CSS 4 starter built on Rsbuild, TypeScript, and Iconify. |
| `@trapar-waves/react-tanstack` | Type-safe React template with TanStack Router, TanStack Query, and Tailwind CSS. |
| `@trapar-waves/react-three-maplibre` | 3D map template combining React Three Fiber, MapLibre, and AntV L7. |
| `@trapar-waves/react-visgl-maplibre` | Geospatial 3D template with Deck.gl overlays on MapLibre. |

![Contributing](assets/readme/headers/contributing.svg)

Contributions are welcome and greatly appreciated! Please follow these steps to contribute:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

![License](assets/readme/headers/license.svg)

MIT License © 2025 Trapar Waves

## 👤 Author

- **Rikka:** [admin@rikka.cc](mailto:admin@rikka.cc)
- **GitHub Profile:** [Muromi-Rikka](https://github.com/Muromi-Rikka)

## 🔗 Links

- **Repository:** https://github.com/Trapar-waves/Captain
- **Issues:** https://github.com/Trapar-waves/Captain/issues
- **Website:** https://trapar-waves.github.io/website/
- **Docs:** https://trapar-waves.github.io/website/docs/

---

Named after the trapar waves of Eureka Seven — we just build templates that ride them.
