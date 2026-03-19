# cpan-repo-AI-bootstrap

Template repository containing common boilerplate files for bringing CPAN distributions up to modern standards with Claude-assisted development.

This is **not** a working Perl distribution. It holds template files that can be copied into CPAN repos that are missing them.

## Template files

| File | Copy to | Purpose |
|------|---------|---------|
| `.gitignore` | `.gitignore` | Ignore build artifacts, editor files, coverage output, perltidy backups |
| `.perltidyrc` | `.perltidyrc` | Perl::Tidy config: 400-char lines, 4-space indent, format-skipping |
| `cpanfile` | `cpanfile` | CI dependency declaration (starter — add your deps) |
| `MANIFEST.SKIP` | `MANIFEST.SKIP` | Exclude repo-only files from the distribution tarball |
| `testsuite.yml` | `.github/workflows/testsuite.yml` | GitHub Actions CI across Linux, macOS, Windows, and all Perl versions |

## Usage

1. Clone or download this repo.
2. Check which files your target CPAN distribution is missing.
3. Copy the relevant files into the target repo.

### Notes

- **`testsuite.yml`** lives in this repo's root directory (not `.github/workflows/`) so it doesn't trigger CI here. Place it at `.github/workflows/testsuite.yml` in the target repo.
- **`cpanfile`** is a starting point. Add your distribution's dependencies — use `requires` for anything that needs CI test coverage, even if it's `recommends` in `Makefile.PL`.
- **`MANIFEST.SKIP`** covers common patterns. Add additional patterns if the target repo has extra files that shouldn't ship in the tarball.
- **`.perltidyrc`** should be copied as-is unless the target repo already has one.
- There is no `MANIFEST` template because that file is repo-specific — every distribution ships different files.

## CI workflow overview

The `testsuite.yml` workflow:

- Triggers on push (all branches) and pull requests
- Runs `make test` and `make disttest` on Ubuntu with system Perl
- Tests across all Perl versions (5.8+, including devel) via `perldocker/perl-tester`
- Runs on macOS and Windows after the Linux matrix passes
- Sets `AUTHOR_TESTING`, `AUTOMATED_TESTING`, and `RELEASE_TESTING` env vars
- Expects `cpanfile` for dependencies and `Makefile.PL` as the build system
- The minimum Perl version setting should be adjusted per distribution
