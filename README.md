# GeetAI Template Engine

> A Next.js template engine for building AI-powered product review, comparison, and buying-guide websites. It combines reusable product templates, a theme system, CMS adapters, affiliate utilities, and SEO infrastructure.

[![CI](https://github.com/filmyplatform2020-eng/geetai-template-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/filmyplatform2020-eng/geetai-template-engine/actions/workflows/ci.yml)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue)
![Next.js](https://img.shields.io/badge/Next.js-16-black)
![React](https://img.shields.io/badge/React-19-61dafb)
![License: MIT](https://img.shields.io/badge/License-MIT-green)

---

## Features

- **Template Engine** — category-based product templates for laptops, phones, watches, cameras, perfume, audio, health, and finance.
- **Theme System** — eight configurable themes with color, typography, glass, animation, and layout settings.
- **CMS Abstraction** — provider-based data access for local files, JSON, Markdown, MDX, YAML, REST, GraphQL, Supabase, PostgreSQL, and headless CMS integrations.
- **Affiliate Utilities** — merchant prioritization, price comparison helpers, regional pricing, and affiliate URL handling.
- **SEO Infrastructure** — Schema.org structured data, Open Graph, Twitter metadata, sitemap, robots.txt, and RSS.
- **Admin Interface** — product, category, brand, template, theme, SEO, affiliate, analytics, and settings screens.
- **Animation System** — Framer Motion, GSAP ScrollTrigger, CSS effects, and Lenis integration.
- **Image Optimization** — responsive image sizing, modern formats, blur placeholders, and lazy loading.
- **Internationalization** — regional configuration and currency display utilities.
- **Personalization and Search** — recently viewed items, related products, trending calculations, and product search.
- **Analytics Integrations** — adapters for common analytics providers.
- **Quality Tooling** — TypeScript, ESLint, Vitest, Playwright, and GitHub Actions CI.

Feature availability depends on the configured providers, environment variables, and deployment setup.

## Requirements

- Node.js 20 or later
- npm
- Git

## Quick Start

```bash
git clone https://github.com/filmyplatform2020-eng/geetai-template-engine.git
cd geetai-template-engine
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Commands

| Command | Description |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run start` | Start the production server |
| `npm run lint` | Run ESLint |
| `npm run typecheck` | Run TypeScript checks |
| `npm run test:run` | Run unit tests once |
| `npm run test:e2e` | Run Playwright end-to-end tests |
| `npm run test:e2e:ui` | Open Playwright UI mode |
| `npm run new-product` | Scaffold a product using the interactive CLI |

Some scripts or integrations may require additional environment configuration.

## Project Structure

```
src/
  app/          # Next.js App Router pages and API routes
  components/   # React UI, layout, animation, and SEO components
  engine/       # Reusable business and presentation logic
  cms/          # CMS abstractions, providers, cache, and adapters
  data/         # Product data
  hooks/        # React hooks
  lib/          # Shared utilities
```

## Architecture

The project follows a layered dependency model intended to keep UI, business logic, and data access separated.

See [ARCHITECTURE.md](./ARCHITECTURE.md) for diagrams and implementation details.

## Documentation

| Document | Description |
|---|---|
| [ARCHITECTURE.md](./ARCHITECTURE.md) | Architecture and data flow |
| [FOLDER_STRUCTURE.md](./FOLDER_STRUCTURE.md) | Folder structure |
| [THEME_ENGINE.md](./THEME_ENGINE.md) | Theme configuration |
| [CMS.md](./CMS.md) | CMS providers and adapters |
| [ADMIN.md](./ADMIN.md) | Admin interface |
| [SEO.md](./SEO.md) | SEO features |
| [AFFILIATE.md](./AFFILIATE.md) | Affiliate utilities |
| [IMAGE_ENGINE.md](./IMAGE_ENGINE.md) | Image handling |
| [ANIMATION.md](./ANIMATION.md) | Animation integrations |
| [TEMPLATE_REGISTRY.md](./TEMPLATE_REGISTRY.md) | Template configuration |
| [PRODUCT_SCHEMA.md](./PRODUCT_SCHEMA.md) | Product data schema |
| [API_REFERENCE.md](./API_REFERENCE.md) | API endpoints |
| [DEPLOYMENT.md](./DEPLOYMENT.md) | Build and deployment |
| [CONTRIBUTING.md](./CONTRIBUTING.md) | Contribution workflow |
| [SECURITY.md](./SECURITY.md) | Security reporting |

## Contributing

Contributions, bug reports, and documentation improvements are welcome. Read [CONTRIBUTING.md](./CONTRIBUTING.md) before opening a pull request. By participating, contributors agree to follow the [Code of Conduct](./CODE_OF_CONDUCT.md).

## Security

Do not report vulnerabilities in public issues. Follow the private reporting guidance in [SECURITY.md](./SECURITY.md).

## License

This project is licensed under the [MIT License](./LICENSE).
