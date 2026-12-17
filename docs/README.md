# dbLinter Documentation

Source of the [dbLinter documentation](https://grisselbav.github.io/dbLinter/), built with [Astro Starlight](https://starlight.astro.build/).

## Structure

| Path                    | Content                                                         |
| ----------------------- | --------------------------------------------------------------- |
| `src/content/docs/`     | Pages (`.mdx`), one route per file, sidebar per directory       |
| `src/assets/images/`    | Screenshots, embedded with relative links                       |
| `public/`               | Static assets, e.g. favicon                                     |
| `astro.config.mjs`      | Site configuration, sidebar, plugins (links validator, mermaid) |

## Commands

Run from this directory:

| Command           | Action                                                     |
| ----------------- | ---------------------------------------------------------- |
| `bun install`     | Install dependencies                                       |
| `bun run dev`     | Start a local dev server at `localhost:4321/dbLinter/`     |
| `bun run build`   | Build the site to `./dist/` and validate the links         |
| `bun run preview` | Preview the build locally                                  |

`npm` works as well.

## Deployment

A push to `main` that changes `docs/**` deploys the site to GitHub Pages via `.github/workflows/deploy-docs.yml`.
