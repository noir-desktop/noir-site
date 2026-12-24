# noir-site

The website for [Noir Desktop](https://github.com/noir-desktop): a static Astro site, hosted on Firebase Hosting.

> **Status: setup only.** The page at [noir-desktop.dev](https://noir-desktop.dev) is a placeholder with the Noir theme. The full site is designed in the Noir Desktop Paper file and not built yet.

## Why

The Noir Desktop projects (shell, launcher, lock screen, ports and more) live in separate repositories, and none of them explains the whole desktop. A visitor has to read several READMEs to see that they share one palette and one design language. This site is the single place that shows them together.

## Install

Requires Node.js 22.23.4 or later and npm.

```bash
git clone https://github.com/noir-desktop/noir-site
cd noir-site
npm install
npm run dev
```

The dev server runs at `http://localhost:4321`.

## Usage

| Command                | Effect                                 |
| ---------------------- | -------------------------------------- |
| `npm run dev`          | Start the dev server.                  |
| `npm run build`        | Build the static site into `dist/`.    |
| `npm run preview`      | Serve `dist/` locally.                 |
| `npm test`             | Run the Vitest tests.                  |
| `npm run lint`         | Run ESLint.                            |
| `npm run format:check` | Check formatting with Prettier.        |
| `npm run check`        | Type-check the Astro files.            |
| `npm run deploy`       | Build and publish to Firebase Hosting. |

## Theme

The colors, radii and fonts come from the Foundations board of the Noir Desktop Paper file. They live in `src/styles/global.css` as Tailwind 4 theme tokens: `bg-surface-base`, `text-text-muted`, `bg-accent-primary` and `rounded-md`, among others. Do not add a color that is not in that file.

## Hosting

The build is static (`output: 'static'`) and is served from the `noir-desktop` site of the `nandomoreira-dev` Firebase project, at `https://noir-desktop.dev`. `firebase.json` sets a one-year immutable cache for `/_astro/**` and these security headers on every response: `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy` and `Permissions-Policy`.

To publish, log in with the Firebase CLI (`firebase login`) and run `npm run deploy`.

## Security

The site is static HTML, CSS and fonts. It runs no server code, makes no network calls, sets no cookies and collects no data. Deploying needs write access to the Firebase project, which is a login on the maintainer's account, not a secret in this repository.

The build tool has a known audit warning: `npm audit` reports 4 moderate findings in `css-what`, pulled in by Astro through `svgo`. They affect the build only, never the published pages. They clear when Astro updates that dependency.

## Contributing

Issues and pull requests are welcome. Run `npm test`, `npm run lint` and `npm run format:check` before opening a pull request.

## License

MIT, Fernando Moreira.
