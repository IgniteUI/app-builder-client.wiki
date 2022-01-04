[`electron-builder`](https://www.electron.build/) is used for creating desktop installers with auto-update capability for Windows, MacOS and Linux. The auto-update is resolved with [auto-updater](https://www.electron.build/auto-update.html).

## Automatic Updates

The electron shell is auto updated from versions stored in this Github repository  with the following process:

- Checks for a new version in the repository.
- Automatically downloads the new version.
- Applies the update when the electron shell closes.

Github settings are read from the package.json which in turn generate an internal app-update.yml that electron-updater uses for checking for new version

All package.json dist scripts do not publish (-p never) since the publishing process is done from the devops release pipeline.

For macOS, a code-signing certificate is needed. For release this is already set up in the pipeline, for dev purposes, contact Claudio or Pablo for instructions.

## Releases

The releases are available on permanent links pointing always to latest:

- Win - https://github.com/IgniteUI/app-builder-client/releases/latest/download/AppBuilder.exe
- Mac - https://github.com/IgniteUI/app-builder-client/releases/latest/download/AppBuilder.dmg
- Linux - https://github.com/IgniteUI/app-builder-client/releases/latest/download/AppBuilder.AppImage


