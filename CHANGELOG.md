# Changelog

## 1.3.7 — 2026-12-24

- Update the asset build to webpack 5.114.2, PostCSS 8.5.35 and postcss-loader 8.2.2.
- Update the locked SymPress packages to their current fixes, among them kernel 1.1.26, assets 1.3.1 and twig-bundle 1.3.7.

## 1.3.6 — 2026-12-23

- Require Twig 3.32.1 for its December 21 security advisories.
- Pin css-select 7.0.0 and htmlparser2 12.0.0 for the error output of Webpack Encore, whose versions depend on a vulnerable domutils. Refresh postcss-selector-parser.

## 1.3.5 — 2026-12-18

- Update affected Symfony components in the lock file to 8.1.15. Update composer/installers to 2.4.0 in both locks.
- Refresh the asset build dependencies and pin css-what 8.1.0 for css-select 4.

## 1.3.4 — 2026-11-28

- Update the locked Symfony components to 8.1.12 for the November 25 security advisories. Update Twig to 3.31.1 for its November security advisories.

## 1.3.3 — 2026-11-23

- Update the asset toolchain: Tailwind CSS and `@tailwindcss/postcss` 4.3.5,
  PostCSS 8.5.33, Webpack Encore 7.2.1 and Playwright 1.65.1.
- Refresh the test-site lock to the theme's current dependency floors and let
  Dependabot watch it.

## 1.3.2 — 2026-11-16

- Require SymPress Assets `^1.2.5`, Kernel `^1.1.16` and Twig Bundle `^1.3.1`, so
  sites cannot resolve releases without the November Symfony security patches.
- Exit the `scripts/` CLI tools when they are not run from the command line, and
  exclude `scripts/`, `.ddev/` and `playwright.config.js` from dist archives.
- Point the `dev-main` branch alias at `1.3.x-dev`.

## 1.3.1 — 2026-11-13

- Update Symfony Dependency Injection to 8.1.11.

## 1.3.0 — 2026-11-13

- Refresh the theme asset toolchain.

## 1.2.2 — 2026-11-06

- Use the Symfony 8.1.11 security patches released on November 4.

## 1.2.1 — 2026-10-30

- Update the JavaScript build and browser-test dependencies.
- Patch PHPUnit and the WordPress browser fixture security updates.
- Provision checksum-pinned WP-CLI for reproducible DDEV browser tests.
- Refresh immutable workflow and action dependencies.

## 1.2.0 — 2026-10-25

- Add `npm run dev-server` for browser reloads on asset, Twig, PHP and
  `theme.json` changes. Builds stay on disk for the local manifest loader; other
  site hosts are opted in through `ENCORE_DEV_SERVER_ALLOWED_HOSTS`.
- Expose the dev server websocket through the DDEV router on port 8080.
- Update the npm lock to fast-uri 3.1.9 for GHSA-w74x-v6f9-j3xg,
  GHSA-xhq7-xmqj-769h, GHSA-wjr9-j795-jxcr and GHSA-333x-w4r6-6crp.

## 1.1.4 — 2026-10-16

- Require the security-patched SymPress Kernel and Twig Bundle and update the
  Composer lock to Symfony 8.1.9 for ExpressionLanguage, YAML and HttpFoundation, including
  CVE-2026-109449 and the request-parser regression fix.
- Select the mobile navigation layout before first paint while keeping the
  application deferred and preserving visible navigation without JavaScript.
- Provide a document-title meta description when a page has no excerpt, tagline
  or archive description; preserve SEO ownership and explicit empty overrides.

## 1.1.2 — 2026-10-03

- Protect main with required CI and PRs; enable secret scanning, push protection
  and Dependabot security updates. Add weekly dependency checks.
- Pin reusable checks to a released main commit and document GitHub no-reply
  attribution for future commits without rewriting published history.

## 1.1.0 — 2026-10-01

- Require Twig Bundle 1.2 with public author profiles, safe filters, admin rendering,
  model dependency injection and native menu-object integration.
- Render the featured post and subsequent grid in two repeatable collection loops,
  with complete section wrappers independent of loop.first/loop.last boundaries.
- Compile Twig templates during linting so unknown functions and filters fail QA.
- Retain stable Assets 1.2 and the official asset-compiler deployment workflow.

## 1.0.1 — 2026-10-01

- Require Twig Bundle 1.1.1 or newer and lock the HTML-filter security fix.
- Correct indentation in the fallback entry point.

## 1.0.0 — 2026-10-01

- Document the GitHub VCS repository required to install the theme's stable tags.
- Freeze the public theme API introduced in 0.2: documented hooks, menu locations,
  textdomain, child-template conventions and layout blocks follow SemVer.
- Publish the deprecation/security policy and official asset-compiler deployment
  path, including production container and Twig cache warmup.
- Retain the verified 0.2.1 runtime and stable Twig Bundle 1.1.0 / Assets 1.2.0 lock.
  WordPress frontend/admin/AJAX, production builds and browser tests gate releases.

## 0.2.1 — 2026-10-01

- Move generic rendering to Twig Bundle 1.1 and asset helpers to Assets 1.2.
- Adopt child-aware `@theme`, lazy Post models, menu/pagination objects and optional ACF metadata.
- Replace the theme-local composers and context hooks; see `UPGRADE-0.2.md`.
- Add real WordPress CI, deployment guidance and an explicit public API policy.

## 0.2.0 — withdrawn

- An incorrectly targeted release was withdrawn immediately. Use 0.2.1 or 1.x;
  the published version number will not be reused.

## 0.1.2 — 2026-10-01

- Use WordPress's native `theme.json` preset variables in frontend and editor
  styles. Replace the token generator with a Tailwind CSS alias map.
- Use `sympress/qa` 0.1.1 for PHP syntax checking instead of a theme-local script.
- Move asset and HTTP checks into `tests/`; expose HTTP checks as `npm run test:http`.
- Remove internal review reports, design drafts and obsolete helper scripts;
  streamline the README and keep browser screenshots in ignored test output.

## 0.1.1 — 2026-10-01

- Require stable Assets `^1.1` and use its public Encore `loadFromArray()` API.
  Remove the theme-local adapter that called the protected parser.
- Validate frontend and editor manifest entries independently, support nested
  build paths, and preserve frontend output when optional editor assets are broken.
- Honor WordPress excerpt filters and support public reusable blocks with cycle,
  depth and total-reference limits. Strip embedded shortcodes before excerpt
  filters run; keep metadata extraction free of rendering side effects.
- Resolve template candidates for the current query and support explicit
  templates/context for callers outside the normal WordPress template loader.
- Add PR/main CI for PHP QA, translations, dependency audits, production assets
  and lazy chunks. Verify both generated token files: `tokens.css` and
  `tailwind-tokens.css`.
- Align design tokens and translation extraction; generate tokens only during
  compilation, and preserve Composer's selected PHP executable for QA commands.

## 0.1.0

- Initial SymPress starter theme with Twig, Tailwind and Webpack Encore.
