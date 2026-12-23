# Development guide

The existing operating system source will be imported separately. Build commands, dependencies, upstream versions and image-generation instructions will be documented after inspecting that source.

## Proposed repository layout

- `docs/`: documentation
- `build/`: image build tooling, if compatible with the imported project
- `tests/`: validation tooling
- `.github/`: repository templates and future CI configuration

Keep credentials, signing keys, generated ISO images and local build caches out of Git. Validate changes in isolated test environments. Do not enable automated publishing until the build and release process has been reviewed.
