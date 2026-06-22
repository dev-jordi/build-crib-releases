# 📦 Build Crib — Releases

Public repository for distributing binary releases managed by [Build Crib](https://github.com/dev-jordi/build-crib).

## Purpose

This repo hosts downloadable binaries (APKs, installers, executables) for projects tracked in the Build Crib deploy console. Direct download links from this repo are shared with end users and testers.

## Structure

Binaries are organized by project and version:

```
<project-name>/
└── <version>-<platform>.<ext>
```

## Usage

### Download a release

Browse the repository or use a direct link provided by Build Crib:

```
https://github.com/dev-jordi/build-crib-releases/raw/main/<project>/<file>
```

### Upload a new release

Releases are uploaded through the [Build Crib](https://github.com/dev-jordi/build-crib) admin panel. Manual uploads via git are also supported:

```bash
git add <file>
git commit -m "release: <project> v<version>"
git push
```

## Related

- [Build Crib](https://github.com/dev-jordi/build-crib) — Deploy console (admin panel)

## License

Private — © 2026 Dev Jordi.
