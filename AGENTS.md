# IXP Manager documentation: agent guide

This repository is the source of <https://docs.ixpmanager.org/>, the public documentation for IXP Manager. IXP Manager runs more than 250 Internet Exchange Points, which are critical infrastructure connecting around 16,000 networks of which nearly 9,000 are unique. The edge peering capacity of these networks is 579 Tbps over 23,000 ports. IXP operators rely on these pages to install, upgrade and configure it. Accuracy matters more than speed. If you aren't sure that something is true of the current code, check the application repository (`inex/IXP-Manager`, usually cloned next to this one) or ask. Don't guess.

## Everything here is public

The content is published under CC BY-SA 4.0, and the repository, commits and pull requests are all public.

- Never include secrets, credentials, real customer or IXP data, internal hostnames or IP addresses, or internal INEX details.
- Use documentation address ranges for examples: `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`, `2001:db8::/32`, ASNs `64496`–`64511`, `65536–65551` (and `4200000000–4294967294` if 32-bit ASNs are required), and the `example.com` domain.
- Example credentials and API keys must be obviously fake. The only exceptions are the published CI test values.

## Structure

- Pages are Markdown under `docs/`. They are grouped by audience: `install/`, `usage/`, `features/`, `grapher/` and `dev/` (developer docs).
- Every page must appear in the `nav` in `mkdocs.yml`, or it won't be reachable. When you add, rename or move a page, update `nav` and any links to it.
- Images go in an `img/` folder next to the pages that use them.
- Link to other pages with relative paths to the `.md` file (e.g. `../usage/users.md`), not to site URLs.
- Available Markdown extensions: `pymdownx.details`, `pymdownx.superfences`, `pymdownx.tilde` and `toc` permalinks (see `mkdocs.yml`).

## Writing

- Match the style of nearby pages: explain why a feature exists and what goes wrong without it, then how to configure it.
- Document every `.env` option a feature adds: its name, default and effect, with an example. The application's `.env.example` should list it too.
- The site is versioned, so a release note isn't required. It is often useful to note the release a change appears in, e.g. "In v7.5.0 ...".
- Give commands in fenced code blocks with a language. Show paths relative to the IXP Manager root.
- When behaviour changes, update every page that describes it, not only the main one. Search `docs/` for the option or command name.

## Building and checking

See `docs/dev/docs.md`. To preview locally:

```sh
./venv/bin/mkdocs serve
```

Run `./venv/bin/mkdocs build` and fix any warnings about broken links or pages missing from `nav` before finishing.

## Publishing

Never run `mike deploy` or push to the `gh-pages` branch. Maintainers publish the versioned site, and deploying to a historical version is never done. Changes are delivered as commits or pull requests to `master` (only when asked).
