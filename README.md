# SDK_WIN_x64_2026

GitHub-ready packaging for the Windows x64 SketchUp and LayOut SDK snapshot stored in this repository.

The repository includes the SDK payload itself:

- `headers/` API headers for SketchUp and LayOut.
- `binaries/` Windows x64 DLL and import-library files.
- `documentation/` offline HTML API reference.
- `samples/` Visual Studio and Ruby extension examples.
- `getting_started.html` and `migration_guide.html` as top-level entry points.

## Quick Start

1. Open `getting_started.html` locally in a browser.
2. Browse the offline API reference in `documentation/sketchup/` and `documentation/layout/`.
3. Open one of the sample solutions in Visual Studio, for example:
   - `samples/WritingToAskpFile/WritingToAskpFile.sln`
   - `samples/GenerateLayOutFromSkp/GenerateLayOutFromSkp.sln`
   - `samples/TextureMapping/TextureMapping.sln`
   - `samples/licensed_ruby_extension/licensed_ruby_extension.sln`

## Repository Notes

- This repository intentionally tracks bundled binaries and generated documentation so the SDK can be used without an extra download step.
- Local build outputs, editor folders, and temporary files are ignored through `.gitignore`.
- `documentation/**` is marked as generated in `.gitattributes` to keep GitHub diffs and language stats cleaner.
- `samples/common/ThirdParty/**` is marked as vendored in `.gitattributes`.

## Legal

This repository contains third-party SDK materials from Trimble.
See [LICENSE.md](LICENSE.md) and `Trimble-Developer-Terms.url` for the governing upstream terms.

Note: `getting_started.html` references `api-terms-of-service.pdf`, but that file is not present in this package. Use the Trimble developer terms link above instead.

## Contributing

Repository-level improvements are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.
