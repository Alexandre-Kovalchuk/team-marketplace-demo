You are generating release notes for one plugin release in this Claude Code
plugin marketplace. Every plugin is versioned on its own and tagged as
`<plugin>--v<version>` (created by `claude plugin tag`). The plugin, version,
tag and commit range of this release are given at the end of this prompt.

The marketplace keeps one changelog, `CHANGELOG.md` in the repository root,
following [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) with
`### Added / Changed / Fixed / Removed` sections.

## Workflow

1. **Read `CHANGELOG.md`** to learn the existing style.
2. **Run `git log <commit range> --oneline --no-merges -- plugins/<plugin>`**
   to list the commits that touched this plugin in this release. If the
   previous tag is `none`, use just the tag as the range (all history up to it).
3. **Categorize each commit** by its conventional-commit prefix:
   - `feat:` → **Added**
   - `fix:` → **Fixed**
   - `refactor:` / `chore:` / `perf:` / `style:` → **Changed**
   - explicit removals → **Removed**
   Rewrite each commit subject as a short, user-facing bullet (drop the
   prefix and make it readable to a non-engineer).
4. **Edit `CHANGELOG.md`**: insert a new section
   `## [<plugin> <version>] - YYYY-MM-DD` (today's date) directly above the
   first existing `## [` heading, with the categorized entries under it.
   Do not change existing entries.

## Constraints

- **Do not commit or push.** The workflow opens a PR a human reviews.
- **Edit only `CHANGELOG.md`.**
- Each bullet must be one line, no trailing period.
- Use exactly these section titles: `Added`, `Changed`, `Fixed`, `Removed`.
  Skip any section that has no entries.
- Match the formatting of the existing entries (blank line after each `###`
  heading, `-` bullets).

## Final output

Return a JSON object matching the requested schema:

- `version`: the version of this release, from the tag, `"X.Y.Z"`, no `v`.
- `release_date`: today's date as `YYYY-MM-DD`.
- `sections`: array of `{title, items[]}` matching the bullets you wrote, in
  the order `Added → Changed → Fixed → Removed` (omit empty ones).

The JSON must mirror the bullets you wrote into `CHANGELOG.md`.
