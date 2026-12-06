# spec-kit-presets

[![Spec Kit](https://img.shields.io/badge/spec--kit-preset-purple?logo=github)](https://github.com/github/spec-kit)

Custom [Spec Kit](https://github.com/github/spec-kit) presets.

## Available Presets

| Preset                                    | Description                                                                            |
| ----------------------------------------- | -------------------------------------------------------------------------------------- |
| [ears-requirements](./ears-requirements/) | Writes the spec template's functional requirements in the EARS patterns (System SHALL) |

## Usage

Install a preset from its release:

```bash
specify preset add --from https://github.com/Scrollout/spec-kit-presets/releases/download/<preset>-v<version>/<preset>.zip
```

Or from a local clone:

```bash
specify preset add --dev ./<preset>
```

## Releases

One tag per preset version: `<preset>-v<version>` (e.g. `ears-requirements-v1.0.2`), matching
`version` in the preset's `preset.yml`.

1. Bump `version` in `<preset>/preset.yml` and the release URL in `<preset>/README.md`; commit and push
2. Tag and push: `git tag <preset>-v<version> && git push origin <preset>-v<version>`

The tag push runs `.github/workflows/release.yml`: it zips the preset directory (`preset.yml` at the
archive root) and creates the release with the asset `<preset>.zip`. If `<preset>/CHANGELOG.md` has
a `## [<version>]` section: it becomes the release notes.

## License

MIT, see [LICENSE](LICENSE).
