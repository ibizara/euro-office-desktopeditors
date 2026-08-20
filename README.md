# Euro-Office DesktopEditors 9.3.1 — Unofficial Community Builds

Unofficial community-built packages of **Euro-Office DesktopEditors 9.3.1** for:

- Windows x64
- Linux x86_64 / amd64
- macOS Intel x86_64 community preview

These binaries were compiled from the public Euro-Office source tree and are provided for testing and community use. They are **not official upstream releases** and come without any warranty. The Windows packages are not Authenticode-signed, the Linux packages are not distributed through a signed package repository, and the macOS application is ad-hoc signed but is not signed with an Apple Developer ID or notarised.

Community build repository:

- <https://github.com/ibizara/euro-office-desktopeditors>

## Release files

### Windows x64

| File | Purpose |
|---|---|
| `Euro-Office-DesktopEditors-Standalone-9.3.1.0-x64.exe` | Inno Setup installer |
| `Euro-Office-DesktopEditors-9.3.1.0-x64.zip` | Portable/unpacked Windows application |

### Linux x86_64 / amd64

| File | Purpose |
|---|---|
| `euro-office-desktopeditors_9.3.1-0_amd64.deb` | Debian/Ubuntu application package |
| `euro-office-desktopeditors-help_9.3.1-0_all.deb` | Debian/Ubuntu offline help package |
| `euro-office-desktopeditors-9.3.1-0.x86_64.rpm` | RPM application package |
| `euro-office-desktopeditors-9.3.1-0-x86_64.tar.xz` | Generic Linux application archive |
| `euro-office-desktopeditors-help-9.3.1-0-any.tar.xz` | Generic Linux offline help archive |

### macOS Intel x86_64

| File | Purpose |
|---|---|
| `Euro-Office-DesktopEditors-9.3.1.0-macOS-x86_64-community-preview.zip` | Intel macOS application archive |
| `Euro-Office-DesktopEditors-9.3.1.0-macOS-x86_64-community-preview.zip.sha256` | SHA-256 checksum for the macOS archive |

The macOS archive requires **macOS 10.13 or later** and was runtime-tested on macOS Catalina 10.15.7.

**Transitional branding notice:** this first macOS community build retains the upstream native application name, bundle metadata, menus and localised ONLYOFFICE wording. The application inside the archive is therefore named `ONLYOFFICE.app`. Euro-Office branding is present in portions of the web interface. The upstream Sparkle update configuration also remains present, so **Check for Updates must not be used** with this build.

Detailed macOS build, patch, verification and packaging notes are in [`MACOS-BUILD.md`](MACOS-BUILD.md).

## Windows runtime requirement

The Microsoft Visual C++ Redistributable is intentionally **not bundled**.

The Windows build was compiled with Visual Studio 2022 Build Tools, so install the latest supported **Microsoft Visual C++ v14 Redistributable for x64** directly from Microsoft:

- Direct Microsoft x64 download:  
  <https://aka.ms/vc14/vc_redist.x64.exe>
- Microsoft documentation:  
  <https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist>

Do not obtain `vc_redist.x64.exe` from unofficial download sites.

## Installation

### Windows installer

1. Install the Microsoft Visual C++ v14 x64 Redistributable if it is not already installed.
2. Run:

   ```text
   Euro-Office-DesktopEditors-Standalone-9.3.1.0-x64.exe
   ```

Windows SmartScreen may warn that the installer has an unknown publisher because this community build is not Authenticode-signed.

### Windows portable ZIP

Extract the ZIP to a writable directory and start:

```text
DesktopEditors.exe
```

### Debian or Ubuntu

On a fresh Debian installation, install the Qt XCB cursor runtime dependency first:

```bash
sudo apt update
sudo apt install -y libxcb-cursor0
```

This library is required by Qt's `xcb` platform plugin. Without it, the application may fail to start with an error similar to:

```text
qt.qpa.plugin: From 6.5.0, xcb-cursor0 or libxcb-cursor0 is needed to load the Qt xcb platform plugin.
```

Install the main application package:

```bash
sudo apt install ./euro-office-desktopeditors_9.3.1-0_amd64.deb
```

Optional offline help:

```bash
sudo apt install ./euro-office-desktopeditors-help_9.3.1-0_all.deb
```

### RPM-based distributions

```bash
sudo dnf install ./euro-office-desktopeditors-9.3.1-0.x86_64.rpm
```

The RPM was produced by the same upstream packaging system, but the main Linux installation testing for this build was performed with Debian packages.

### macOS Intel ZIP

1. Download both the ZIP and its adjacent `.sha256` file.
2. Verify the archive:

   ```bash
   shasum -a 256 -c        Euro-Office-DesktopEditors-9.3.1.0-macOS-x86_64-community-preview.zip.sha256
   ```

3. Extract the ZIP and move `ONLYOFFICE.app` to `/Applications`.
4. On first launch, Control-click `ONLYOFFICE.app`, select **Open**, and confirm the Gatekeeper prompt if one appears.

The application is ad-hoc signed for integrity checking but is not Developer ID signed or notarised. Do not use **Check for Updates** because the embedded updater configuration belongs to the upstream application.

## Source snapshot

Main repository:

- <https://github.com/Euro-Office/DesktopEditors>
- Commit: `16d1a016bd93d907d72b51633ff5f795785acbdd`

Submodule revisions used:

| Submodule | Commit |
|---|---|
| `core` | `fb7bb6af7ab4241fe3f80dbc45f07da1ca21218c` |
| `core-fonts` | `2de90688e07e2442a5fffc434fdf0a3d212c1f42` |
| `desktop-apps` | `e5f89e272861a58b395d02f09c5f3df814ab56e4` |
| `desktop-sdk` | `6f39508e986207cdb9911f00f234f7feb4555544` |
| `dictionaries` | `08d46f8631b82af00f83b28657c54ed1aaf9e3fc` |
| `document-templates` | `d697ab3d75dbec104e4a99f47852398752cb2ace` |
| `sdkjs` | `bf4a2db383f2dc9712c328e8704d3c58abb6a93e` |
| `sdkjs-forms` | `e7859d1d421f14848a3114d7a22e55608d9c98f7` |
| `web-apps` | `c6368d5eaa92b2178da722cd4792946403b4c42f` |

Clone the same source snapshot with:

```bash
git clone --recursive https://github.com/Euro-Office/DesktopEditors.git
cd DesktopEditors
git checkout 16d1a016bd93d907d72b51633ff5f795785acbdd
git submodule sync --recursive
git submodule update --init --recursive
```

## Why source changes were required

The source snapshot did not build and package cleanly on the Windows, Debian Trixie and macOS build hosts without several corrections. This README records the Windows and Linux changes made for these release binaries. The macOS toolchain, source corrections, deployment-target audit, signing and packaging procedure are documented separately in [`MACOS-BUILD.md`](MACOS-BUILD.md).

---

# Windows build

## Windows build environment

The successful Windows x64 build used:

- Git for Windows
- Docker Desktop with WSL 2 and Linux containers
- Visual Studio Build Tools 2022
- MSVC v141 compatibility toolset
- ATL and MFC
- Windows 10 SDK `10.0.19041.0`
- Windows Debugging Tools
- CMake
- Ninja
- Python 3.12
- `aqtinstall`
- Strawberry Perl
- Cygwin with Bash, `sh`, and `make`
- Inno Setup 6
- Qt 6.10.1 built by the project tooling
- Project-built ICU, V8 and CEF dependencies

This warning was harmless and only meant compilation ran without a compiler cache:

```text
WARNING: sccache not found on PATH - building WITHOUT a compiler cache.
```

## 1. Corrected the Windows build working directory

File:

```text
build/windows/build.ps1
```

Changed conceptually from:

```powershell
Push-Location (Join-Path $RepoRoot 'build')
```

to:

```powershell
Push-Location (Join-Path $RepoRoot 'build\windows')
```

## 2. Restored `VCPKG_ROOT` after loading Visual Studio

The Visual Studio environment initialisation could overwrite or remove the expected vcpkg environment. The build script was changed so that:

```powershell
$env:VCPKG_ROOT = $VcpkgRoot
```

is restored after the Visual Studio environment setup.

## 3. Set the release build number to `0`

The original Windows default used a development build number such as `dev.1`.

For these packages:

```text
Product version: 9.3.1
Build number:    0
Package version: 9.3.1.0
```

The build was invoked with:

```powershell
-ProductVersion "9.3.1"
-BuildNumber "0"
```

The Windows script already generated the package version using:

```powershell
$VersionFull = "$ProductVersion.0"
```

## 4. Fixed the V8 `gclient_paths.patch` failure

Both Windows and Linux failed while preparing V8:

```text
Applying patch: gclient_paths.patch failed
error: patch failed: gclient_paths.py
error: gclient_paths.py: patch does not apply
```

The patch depended on the exact current contents of `depot_tools/gclient_paths.py`.

File changed:

```text
core/Common/3dParty/v8/nc-build.py
```

Instead of applying `gclient_paths.patch`, the script now removes the relevant `@functools.lru_cache` decorators semantically after the depot_tools/V8 synchronisation step. The obsolete `gclient_paths.patch` entry was skipped.

This preserved the intended source transformation without depending on fixed line numbers or patch context.

## 5. Stopped Docker from copying an entire Linux container root into `common`

The original Windows common-content export could copy unintended container-root content into the Windows application tree. This caused artefacts such as:

```text
.dockerenv
dev\
etc\
```

to enter the Windows build and installer.

The Windows build script was changed to copy only the intended common payload:

```text
index.html
editors
converter
providers
dictionaries
fonts
```

No Linux root directories should appear in the final Windows package.

## 6. Added a repository `.dockerignore`

A Windows common rebuild attempted to send over 36 GB as the Docker build context and failed on a generated ICU path:

```text
invalid file request third_party/work/icu/icu/LICENSE
```

A root `.dockerignore` was added:

```dockerignore
# Native Windows dependency and build outputs
third_party/
desktopeditors/
.vcpkg/
common/

# Docker and package outputs
build/.docker-cache/
build/deploy/
build/linux/deploy/
desktop-apps/package/build/
desktop-apps/package/zip/*.zip
desktop-apps/package/inno/*.exe

# Temporary language artefacts
**/__pycache__/
**/*.pyc
```

This prevents local build trees from being resent as Docker source context.

## 7. Built the main program as a Windows GUI executable

File:

```text
desktop-apps/win-linux/CMakeLists.txt
```

The main target was explicitly marked as a Windows GUI application:

```cmake
if(WIN32)
    set_target_properties(
        DesktopEditors
        PROPERTIES WIN32_EXECUTABLE TRUE
    )
    target_link_options(
        DesktopEditors
        PRIVATE "/SUBSYSTEM:WINDOWS"
    )
endif()
```

Verification with `dumpbin` showed:

```text
DesktopEditors.exe
2 subsystem (Windows GUI)
```

## 8. Prevented `editors_helper.exe` from opening multiple console windows

The main application launches several helper processes. The helper was originally a Windows console executable:

```text
editors_helper.exe
3 subsystem (Windows CUI)
```

This caused several visible black console windows during normal application startup.

The helper target was changed to use the GUI subsystem while retaining its existing `main()` entry point:

```cmake
if(WIN32)
    target_link_options(
        editors_helper
        PRIVATE
        "/SUBSYSTEM:WINDOWS"
        "/ENTRY:mainCRTStartup"
    )
endif()
```

After rebuilding:

```text
editors_helper.exe
2 subsystem (Windows GUI)
```

`x2t.exe` remains a console application because it is a command-line conversion tool.

## 9. Excluded Qt debug DLLs from the release package

The initial Windows output contained both release and debug Qt libraries, for example:

```text
Qt6Core.dll
Qt6Cored.dll
Qt6Widgets.dll
Qt6Widgetsd.dll
```

The CMake installation rules were changed to exclude files matching:

```cmake
PATTERN "*d.dll" EXCLUDE
```

from Qt runtime and plugin installation.

## 10. Fixed the missing Windows application icon

The Inno shortcuts expected:

```text
{app}\app.ico
```

but the icon was not copied into the installed directory.

The source icon used was:

```text
desktop-apps/win-linux/extras/projicons/res/icons/desktopeditors.ico
```

It was copied to:

```text
desktop-apps/package/inno/res/app.ico
```

The Inno `[Files]` section was updated:

```inno
Source: "res\app.ico"; DestDir: "{app}"; DestName: "app.ico"; Flags: ignoreversion
```

The existing shortcut and uninstall entries retained:

```text
IconFilename: {app}\app.ico
UninstallDisplayIcon={app}\app.ico
```

This gives the installed application the stacked blue, green and red Euro-Office icon.

## 11. Cleaned stale Windows output before the final package

Before the final rebuild, these outputs were removed and recreated:

```text
desktopeditors\
desktop-apps\package\build\x64\
desktop-apps\package\zip\*.zip
desktop-apps\package\inno\*.exe
```

The previous installed version was uninstalled before testing the corrected package.

## 12. Windows build commands

Initial/common build:

```powershell
cd C:\path\to\DesktopEditors

.\build\windows\build.ps1 `
    -BuildCommon `
    -ProductVersion "9.3.1" `
    -BuildNumber "0" `
    -InnoRoot "C:\Program Files (x86)\Inno Setup 6"
```

After common content had already been generated:

```powershell
.\build\windows\build.ps1 `
    -ProductVersion "9.3.1" `
    -BuildNumber "0" `
    -InnoRoot "C:\Program Files (x86)\Inno Setup 6"
```

Final installer location:

```text
desktop-apps\package\inno\Euro-Office-DesktopEditors-Standalone-9.3.1.0-x64.exe
```

Portable ZIP location:

```text
desktop-apps\package\zip\
```

## 13. Harmless Windows packaging warnings

Inno Setup emitted warnings about older or incomplete translated message files and several unused variables. The installer still completed successfully.

Those warnings were not the cause of the runtime console-window or missing-icon problems.

---

# Linux build

## Linux build environment

The Linux x86_64 build used:

- Debian Trixie under WSL
- Docker Desktop BuildKit/Buildx through WSL integration
- Docker Linux containers
- The repository-provided `build/linux/build.sh`
- Build number `0`

The resulting packages were installed and tested on a separate Debian system.

## 1. Set the Linux package build number to `0`

File:

```text
build/linux/build.sh
```

Changed:

```bash
BUILD_NUMBER="dev.0"
```

to:

```bash
BUILD_NUMBER="0"
```

This produced package versions such as:

```text
9.3.1-0
```

## 2. Fixed Docker Desktop credential-helper execution under WSL

The initial Linux build failed while pulling from GHCR because Docker in Debian WSL attempted to execute the Windows credential helper:

```text
docker-credential-desktop.exe: exec format error
```

A separate Linux-safe Docker configuration was created under:

```text
~/.docker-eurooffice
```

The copied Docker config was cleaned with `jq` to remove:

```json
"credsStore"
"credHelpers"
```

The build then used:

```bash
export DOCKER_CONFIG="$HOME/.docker-eurooffice"
```

## 3. Applied the same semantic V8 fix as Windows

The Linux build encountered the same `gclient_paths.patch` failure. The same change to:

```text
core/Common/3dParty/v8/nc-build.py
```

removed the relevant decorators directly and skipped the brittle patch application.

## 4. Corrected Debian and RPM publisher metadata

The initial Linux package metadata still contained upstream defaults:

```text
Maintainer: Ascensio System SIA <support@onlyoffice.com>
Publisher URL: http://onlyoffice.com
```

File changed:

```text
desktop-apps/package/Makefile
```

The metadata used for these packages was changed to:

```text
Publisher name: Euro-Office contributors
Publisher URL:  https://github.com/Euro-Office
Support URL:    https://github.com/Euro-Office/DesktopEditors/issues
Support email:  euro-office-team@proton.me
```

## 5. Corrected the Linux desktop icon set

The original Linux Euro-Office icon set was a generic cyan document outline, while the Windows package used the intended stacked blue, green and red Euro-Office logo.

The Debian package installs application icons at:

```text
16x16
24x24
32x32
48x48
64x64
128x128
256x256
```

The package source files were identified as:

```text
desktop-apps/package/common/linux/icons-eo/16x16.png
desktop-apps/package/common/linux/icons-eo/24x24.png
desktop-apps/package/common/linux/icons-eo/32x32.png
desktop-apps/package/common/linux/icons-eo/48x48.png
desktop-apps/package/common/linux/icons-eo/64x64.png
desktop-apps/package/common/linux/icons-eo/128x128.png
desktop-apps/package/common/linux/icons-eo/256x256.png
```

All seven were regenerated from:

```text
desktop-apps/win-linux/extras/projicons/res/icons/desktopeditors.ico
```

The desktop entry remains:

```ini
Icon=euro-office-desktopeditors
```

Linux resolves that icon name through the hicolor theme and now finds the corrected artwork at each size.

## 6. Linux build command

```bash
export DOCKER_CONFIG="$HOME/.docker-eurooffice"

cd ~/src/DesktopEditors/build/linux

./build.sh 2>&1 |
    tee -a ~/euro-office-linux-build.log
```

Buildx may ask for permission to read the repository path. Granting that filesystem entitlement is required for the repository-backed Bake contexts.

## 7. Linux output packages

```text
euro-office-desktopeditors_9.3.1-0_amd64.deb
euro-office-desktopeditors-help_9.3.1-0_all.deb
euro-office-desktopeditors-9.3.1-0.x86_64.rpm
euro-office-desktopeditors-9.3.1-0-x86_64.tar.xz
euro-office-desktopeditors-help-9.3.1-0-any.tar.xz
```

## 8. Harmless Linux BuildKit cache warnings

The build occasionally ended with warnings such as missing local cache manifests:

```text
local cache import ... index.json: no such file or directory
```

One run also showed a short-lived BuildKit layer lock after package export.

These were not packaging failures when the log had already shown:

```text
exporting to client directory
copying files ... done
DONE
```

The output directory was checked directly after each build.

## 9. Linux does not have the Windows console-subsystem problem

Windows distinguishes between console and GUI PE subsystems. Linux does not use that mechanism.

Starting Euro-Office from a Linux desktop launcher does not create separate terminal windows. Starting it manually from an existing terminal may display diagnostic warnings in that terminal.

---

# macOS build

The macOS release uses the same pinned 9.3.1 source snapshot listed above.

Key release facts:

- Main application architecture: Intel `x86_64`
- Minimum supported macOS version: `10.13`
- Runtime validation: macOS Catalina `10.15.7`
- Distribution format: ZIP containing `ONLYOFFICE.app`
- Signing: ad-hoc signature; no Apple Developer ID and no notarisation
- Branding status: transitional native shell retaining upstream ONLYOFFICE wording
- Update status: no Euro-Office update channel; do not use the embedded upstream updater

See [`MACOS-BUILD.md`](MACOS-BUILD.md) for the complete reproducible build record.

---

---

# Verification

## Release SHA-256 checksums

```text
605cd24cc50d4b224aa8408ea158ff96c9e5d7705743678505e59fc500e3401f  Euro-Office-DesktopEditors-9.3.1.0-x64.zip
9376a27daf3c2e1e0a1e3d408c4658e404b6c517204e31eab834b4175174d10c  Euro-Office-DesktopEditors-Standalone-9.3.1.0-x64.exe
873524fa42f27ba97ba80230e0967302301a6b73b635c0b4a6c323ffb0c3a195  euro-office-desktopeditors_9.3.1-0_amd64.deb
0be70f80a7a298870056955b6fc709296d4e47b543984e106c8a9e41d1eda298  euro-office-desktopeditors-help_9.3.1-0_all.deb
d4a22750d498288e010a0715500ca8814b7347c3fd151ad6c4b9488574cf8bec  euro-office-desktopeditors-9.3.1-0.x86_64.rpm
500f9357af6f55ac73fac2110e11b35cb9b4d6f27efa4ec49952b8ee0fb3d307  euro-office-desktopeditors-9.3.1-0-x86_64.tar.xz
bee867773cc1d2cf1f24e2daea70b0623364c6cba71d0bf2e55a98e9a73cebdc  euro-office-desktopeditors-help-9.3.1-0-any.tar.xz
```

When `SHA256SUMS.txt` is downloaded alongside the release assets, verify it with:

```bash
sha256sum -c SHA256SUMS.txt
```

On Windows, individual files can be checked with:

```powershell
Get-FileHash .\Euro-Office-DesktopEditors-Standalone-9.3.1.0-x64.exe -Algorithm SHA256
Get-FileHash .\Euro-Office-DesktopEditors-9.3.1.0-x64.zip -Algorithm SHA256
```

The macOS archive has its own adjacent checksum file:

```bash
shasum -a 256 -c     Euro-Office-DesktopEditors-9.3.1.0-macOS-x86_64-community-preview.zip.sha256
```

## Verify Windows executable subsystems

Using a Visual Studio developer command environment:

```cmd
dumpbin /headers DesktopEditors.exe | findstr /i subsystem
dumpbin /headers editors_helper.exe | findstr /i subsystem
dumpbin /headers converter\x2t.exe | findstr /i subsystem
```

Expected:

```text
DesktopEditors.exe  -> Windows GUI
editors_helper.exe  -> Windows GUI
x2t.exe             -> Windows CUI
```

## Verify Debian metadata

```bash
dpkg-deb -f \
    euro-office-desktopeditors_9.3.1-0_amd64.deb \
    Package Version Maintainer Homepage Description
```

## Inspect a Debian package without installing it

```bash
rm -rf /tmp/euro-office-package
mkdir -p /tmp/euro-office-package

dpkg-deb -x \
    euro-office-desktopeditors_9.3.1-0_amd64.deb \
    /tmp/euro-office-package
```

## Verify the macOS application

After extracting the archive:

```bash
app="ONLYOFFICE.app"

file "$app/Contents/MacOS/ONLYOFFICE"
lipo -archs "$app/Contents/MacOS/ONLYOFFICE"

/usr/libexec/PlistBuddy     -c 'Print :LSMinimumSystemVersion'     "$app/Contents/Info.plist"

codesign     --verify     --deep     --strict     --verbose=2     "$app"
```

Expected key results:

```text
Mach-O 64-bit executable x86_64
x86_64
10.13
valid on disk
satisfies its Designated Requirement
```

# Known limitations

- Fresh Debian installations require `libxcb-cursor0` for Qt's XCB platform plugin. Install it with `sudo apt install -y libxcb-cursor0` before launching the application.
- These are unofficial community binaries.
- Windows may display a SmartScreen warning because the packages are not Authenticode-signed.
- The Linux packages are not distributed through a signed APT or RPM repository.
- The macOS application is ad-hoc signed but is not Developer ID signed or notarised.
- The macOS release is Intel `x86_64` only and is distributed as a ZIP; no DMG is included.
- The macOS native shell is transitional and retains upstream ONLYOFFICE wording, bundle metadata and the name `ONLYOFFICE.app`.
- No Euro-Office automatic update channel is provided. The upstream Sparkle configuration remains embedded in the macOS application and must not be used.
- The build required source-level workarounds that may become unnecessary or need adjustment in later upstream revisions.
- The generic Linux archives are packaging outputs, not a replacement for distribution-native dependency management.
- The release was built specifically from the source revisions listed above; later source revisions may behave differently.

# Licensing and attribution

Euro-Office DesktopEditors and its components remain subject to the licences supplied in the upstream source tree and packaged licence files.

Relevant upstream projects:

- <https://github.com/Euro-Office/DesktopEditors>
- <https://github.com/Euro-Office/desktop-apps>
- <https://github.com/Euro-Office/core>

The application contains third-party components with their own licence terms. Review the included `LICENSE`, `LICENSE.txt`, `3DPARTYLICENSE`, and related files before redistribution.

Euro-Office, ONLYOFFICE, Microsoft, Windows, Debian, GitHub and other names may be trademarks of their respective owners. This community release is not endorsed by those organisations.
