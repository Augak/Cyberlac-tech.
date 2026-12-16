# Cyberlac-tech.

![Cyberlac-tech — content operations starter](docs/assets/cyberlac-banner.svg)

**A flexible starting point for content-led websites.**

Cyberlac-tech is a customizable content-operations starter based on Netlify’s Content Ops Starter. The repository combines a Next.js site with a flexible content model, reusable components, Git-based content editing, visual-editor configuration and Algolia search setup.

[Repository](https://github.com/Augak/Cyberlac-tech.) · [MIT licence](LICENSE) · [Upstream starter demo](https://content-ops-starter.netlify.app/) *(reference demo, not a Cyberlac.tech deployment)*

## What is included

- **Next.js 15 + React 19** application structure with TypeScript and Tailwind CSS.
- **Content model and page components** organised in `content/` and `src/`.
- **Netlify Visual Editor / Git Content Source** configuration through `stackbit.config.ts` and `@stackbit/cms-git`.
- **Algolia search integration** dependencies and environment-variable setup.
- Netlify build configuration and reusable image assets in `public/images/`.

This is a starter to customize. The upstream demo shows the starter experience; it is not evidence of a separately deployed Cyberlac-tech product.

## Run locally

Use the Node version recorded in `.nvmrc`, then install dependencies and start Next.js:

```bash
npm install
npm run dev
```

Open `http://localhost:3000`. Build and run the production server with:

```bash
npm run build
npm start
```

### Optional: Netlify Visual Editor

The starter README documents the Stackbit Visual Editor CLI workflow. Install the CLI, then run it in a second terminal from the repository root:

```bash
npm install -g @stackbit/cli
stackbit dev
```

Follow the URL printed by the CLI to connect the editor to your Netlify project.

### Optional: Algolia search

To configure search, create an Algolia application and index, then set these environment variables in your local environment or Netlify site settings:

- `NEXT_PUBLIC_ALGOLIA_APP_ID`
- `NEXT_PUBLIC_ALGOLIA_SEARCH_API_KEY` — search-only key
- `NEXT_PUBLIC_ALGOLIA_INDEX_NAME`

Do not commit secret keys. The search integration will not be configured until valid project credentials are supplied.

## Project structure

| Path | Role |
| --- | --- |
| `content/` | Content source |
| `src/` | Application pages, components, styles and utilities |
| `public/images/` | Site image and illustration assets |
| `stackbit.config.ts` | Visual-editor / content-source configuration |
| `netlify.toml` | Netlify build settings |

## Licence

Released under the [MIT License](LICENSE).

---

Built to be adapted: make the content model and components fit the site you want to publish.