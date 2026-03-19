# cpan-repo-AI-bootstrap

This is a **template repository** containing common boilerplate files needed when bringing a CPAN distribution up to modern standards for Claude-assisted development.

## Purpose

When working on a CPAN repo that is missing standard configuration files, copy the relevant files from this template into that repo. This repo is NOT a working Perl distribution itself — it only holds template files.

## Available template files

| File | Copy destination | Description |
|------|-----------------|-------------|
| `.gitignore` | `.gitignore` | Standard ignores for Perl build artifacts, editor files, coverage output, and perltidy backups |
| `.perltidyrc` | `.perltidyrc` | Perl::Tidy configuration (400-char lines, 4-space indent, format-skipping support) |
| `cpanfile` | `cpanfile` | Dependency declaration for CI (see cpanfile semantics below) |
| `MANIFEST.SKIP` | `MANIFEST.SKIP` | Patterns for files excluded from the distribution tarball |
| `testsuite.yml` | `.github/workflows/testsuite.yml` | GitHub Actions CI workflow for CPAN distributions. It covers tests on multiple perl versions, windows, and mac. |

## How to use these files

When setting up a CPAN repo, check which of the above files are missing and copy them over. Key notes:

- **`testsuite.yml`** is stored in the repo root (not `.github/workflows/`) to avoid triggering CI on this template repo. When copying to a target repo, place it at `.github/workflows/testsuite.yml`. 
- **`.perltidyrc`** should be copied as-is. All Perl code in maintained repos should conform to this style. If a policy file already exists, skip this.
- **`.gitignore`** can be copied as-is or merged with an existing `.gitignore` in the target repo.
- **`cpanfile`** is a starting point. Add the target repo's dependencies to it (see cpanfile semantics below).
- **`MANIFEST.SKIP`** can usually be copied as-is. Add additional skip patterns if the target repo has extra files that should not appear in the distribution (e.g., repo-specific Makefiles for subdirectories).

## cpanfile vs Makefile.PL dependency semantics

The `cpanfile` is used by CI to install dependencies before running tests. It is **not** included in the CPAN distribution tarball (it is listed in `MANIFEST.SKIP`). `Makefile.PL` remains the authoritative source of dependency metadata for CPAN. The cpanfile should include all recommends from the Makefile.PL so that as many tests as possible can run.

Key rules:
- Dependencies that need CI test coverage **must** use `requires` in `cpanfile`, even if they are `recommends` in `Makefile.PL`. For example, an optional runtime dependency like `LWP::UserAgent` should be `requires` in `cpanfile` so CI actually tests the code paths that use it.
- Do **not** change `requires` to `recommends` in `cpanfile` for dependencies that need CI coverage.
- Use `on 'configure'`, `on 'test'`, and bare `requires` sections as appropriate (see the template for structure).

## MANIFEST and MANIFEST.SKIP semantics

- **`MANIFEST`** lists every file included in the distribution tarball (`make dist`). If a file is not in `MANIFEST`, it will not be shipped to CPAN. This file must be kept up to date as files are added or removed from the repo. `MANIFEST` is repo-specific — there is no template for it here because every distribution has different files.
- **`MANIFEST.SKIP`** lists patterns for files that should **never** appear in the distribution. This includes repo-only files like `.git/`, `.github/`, `.gitignore`, `.perltidyrc`, `cpanfile`, and build artifacts like `MYMETA.*` and `Makefile`. When `make manifest` is run, files matching these patterns are automatically excluded. The template here covers the common patterns shared across most CPAN repos.

## CI workflow details

The `testsuite.yml` workflow:
- Runs on push (all branches) and pull requests
- First runs `make test` and `make disttest` on ubuntu-latest with system Perl
- Then tests across all Perl versions (including devel) using `perldocker/perl-tester` containers
- Runs on macOS and Windows after the Linux matrix passes
- Expects a `cpanfile` for dependency declaration and `Makefile.PL` as the build system
- Sets `AUTHOR_TESTING`, `AUTOMATED_TESTING`, and `RELEASE_TESTING` environment variables
- NOTE that there is a setting for minimum perl version which should be adjusted based on the source code of the local repo.