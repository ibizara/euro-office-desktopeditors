# Building Euro-Office DesktopEditors 9.3.1 for macOS Intel

This document records the build environment, source corrections, Xcode settings, compatibility audit and packaging procedure used for the macOS Intel community build.

It is a factual build record for the pinned DesktopEditors 9.3.1 source snapshot listed in the main [`README.md`](README.md). It does not describe later upstream revisions.

## Release result

The resulting release has these properties:

- Product version: `9.3.1`
- Package version: `9.3.1.0`
- Main architecture: Intel `x86_64`
- Minimum supported system: macOS `10.13`
- Runtime validation: macOS Catalina `10.15.7`
- Archive format: ZIP
- Application name inside the archive: `ONLYOFFICE.app`
- Signing: ad-hoc
- Apple Developer ID: not used
- Notarisation: not performed
- Archive name:

  ```text
  Euro-Office-DesktopEditors-9.3.1.0-macOS-x86_64-community-preview.zip
  ```

## Transitional branding status

This is a transitional Euro-Office macOS build.

The web editor contains Euro-Office branding in portions of the interface, but the native macOS shell retains upstream ONLYOFFICE elements, including:

- the application bundle name `ONLYOFFICE.app`
- native menu and localised strings
- bundle metadata
- bundle identifier `asc.onlyoffice.ONLYOFFICE`
- Sparkle updater configuration

The native shell was not comprehensively rebranded for this release because doing so would require coordinated changes across localised resources, bundle metadata, update configuration and native code.

The embedded upstream updater must not be used. This release does not provide a Euro-Office automatic update channel.

---

# Build environment

## macOS toolchain

The successful Intel build used:

- macOS Sonoma build host
- Xcode `15.4` (`15F31d`)
- macOS SDK `14.5`
- Homebrew Intel prefix `/usr/local`
- Python `3.12.14`
- CMake `3.30.9`
- Node.js `20`
- `grunt-cli` `1.5.0`
- Qt `6.10.1`
- Git
- Ninja
- Ruby
- `pkg-config`
- Autoconf
- Automake
- Libtool
- NASM
- Yasm
- Gperf
- Bison
- Flex
- ccache
- jq
- wget
- rsync

The build target was Intel `x86_64`.

## Xcode selection

```bash
sudo xcode-select \
    --switch /Applications/Xcode.app/Contents/Developer

xcodebuild -version
xcrun --show-sdk-version
```

Expected versions:

```text
Xcode 15.4
Build version 15F31d
14.5
```

## Python environment

A dedicated virtual environment was used:

```bash
python3.12 -m venv "$HOME/venvs/euro-office"

source "$HOME/venvs/euro-office/bin/activate"

python -m pip install --upgrade pip
python -m pip install "cmake==3.30.9" aqtinstall
```

CMake `3.30.9` was required because newer CMake releases rejected policy settings used by the vendored x265 build.

Verify the active CMake:

```bash
command -v cmake
cmake --version
```

Expected executable:

```text
$HOME/venvs/euro-office/bin/cmake
```

## Qt

Qt `6.10.1` was installed under:

```text
$HOME/Qt/6.10.1/macos
```

Verify:

```bash
"$HOME/Qt/6.10.1/macos/bin/qmake" -query QT_VERSION
file "$HOME/Qt/6.10.1/macos/lib/QtCore.framework/Versions/A/QtCore"
```

## Shell environment

The build shell used the virtual-environment CMake, Node.js 20 and Qt tools:

```bash
source "$HOME/venvs/euro-office/bin/activate"

export PATH="/usr/local/opt/node@20/bin:$HOME/Qt/6.10.1/macos/bin:$PATH"
export CMAKE_BUILD_PARALLEL_LEVEL=12

unset MAKEFLAGS
```

`MAKEFLAGS` was deliberately unset. Passing a global recursive `-j` value caused a race in the OpenSSL build.

---

# Source revisions

## DesktopEditors

The main repository and submodule revisions are recorded in [`README.md`](README.md).

Main commit:

```text
16d1a016bd93d907d72b51633ff5f795785acbdd
```

## build_tools

The macOS build used:

```text
Tag:    v9.3.1.11
Commit: b33d92a32e5141f44a6ba41986530c1f20d46856
```

The `build_tools` checkout was placed at:

```text
DesktopEditors/build_tools
```

## onlyoffice.github.io content

The content checkout used:

```text
Commit: 9e8648983875fa6eed74ca7f558134dc7732b928
```

---

# build_tools configuration

The relevant configuration values were:

```text
update="0"
branch="master"
clean="0"
module="desktop"
develop="0"
beta="0"
platform="mac_64"
qt-dir="/Users/your-account/Qt/6.10.1"
multiprocess="0"
```

Notes:

- `update="0"` preserves the pinned source revisions.
- `branch="master"` is not used to update source when `update="0"`.
- `clean="0"` avoids deleting completed third-party outputs during incremental correction.
- `multiprocess="0"` avoids recursive build races.
- `qt-dir` must be an absolute path for the local account.

---

# Source and build corrections

## 1. OpenSSL architecture selection

File:

```text
build_tools/scripts/core_common/modules/openssl.py
```

Loose string checks for macOS were replaced with exact platform checks for:

```text
mac_64
mac_arm64
```

This prevented the Intel build from entering the ARM configuration path.

The Intel OpenSSL build was completed serially. `MAKEFLAGS` remained unset for subsequent runs.

## 2. CMake version

The Homebrew CMake version used initially was too new for the policy declarations in the vendored x265 project.

The active build CMake was pinned to:

```text
3.30.9
```

## 3. Katana header include

File:

```text
core/Common/3dParty/html/css/src/CCssCalculator_Private.h
```

The Katana include was corrected to:

```cpp
#include "../../katana-parser/src/katana.h"
```

## 4. Hyphen include path

File:

```text
core/DesktopEditor/graphics/pro/fontengine.pri
```

The vendored Hyphen include root was added:

```qmake
# Hyphen headers
INCLUDEPATH += $$PWD/../../../Common/3dParty/hyphen
```

## 5. Gumbo includes

The affected Gumbo-using source files were corrected to include the actual vendored `gumbo.h` using paths relative to their source locations.

The original include paths did not resolve against the source layout used by this snapshot.

## 6. MD4C include

File:

```text
core/Common/3dParty/md/md2html.cpp
```

The MD4C HTML header include was corrected to:

```cpp
#include "md4c/src/md4c-html.h"
```

## 7. Hunspell include

File:

```text
desktop-sdk/ChromiumBasedEditors/lib/src/spellchecker.cpp
```

The vendored Hunspell header include was corrected to:

```cpp
#include "../../../../core/Common/3dParty/hunspell/hunspell/src/hunspell/hunspell.h"
```

## 8. V8 depot_tools correction

The semantic V8 correction documented in the main README was retained:

```text
core/Common/3dParty/v8/nc-build.py
```

The obsolete `gclient_paths.patch` application was skipped and the relevant `functools.lru_cache` decorators were removed semantically after synchronisation.

## 9. Web build dependencies

Install the matching Grunt command-line tool:

```bash
npm install -g grunt-cli@1.5.0
```

Install development dependencies for the web build:

```bash
cd web-apps/build
npm install --include=dev
```

Verify that `time-grunt` is installed locally:

```bash
test -d node_modules/time-grunt
```

Do not run `npm audit fix` as part of reproducing this pinned build.

## 10. Intel deployment target

Project:

```text
desktop-apps/macos/ONLYOFFICE.xcodeproj
```

The active `ONLYOFFICE-x86_64` Debug and Release configurations were set to:

```text
MACOSX_DEPLOYMENT_TARGET = 10.13;
```

The other schemes retain their own targets:

```text
ONLYOFFICE-arm     -> 11.0
ONLYOFFICE-v8      -> 10.11
ONLYOFFICE-x86_64  -> 10.13
```

Verify the Intel scheme:

```bash
cd desktop-apps/macos

xcodebuild \
    -project ONLYOFFICE.xcodeproj \
    -scheme ONLYOFFICE-x86_64 \
    -configuration Release \
    -showBuildSettings |
grep -E '^[[:space:]]*(TARGET_NAME|MACOSX_DEPLOYMENT_TARGET) ='
```

Expected:

```text
MACOSX_DEPLOYMENT_TARGET = 10.13
TARGET_NAME = ONLYOFFICE-x86_64
```

---

# Build procedure

## 1. Build the shared desktop payload

From the `build_tools` checkout:

```bash
cd build_tools

source "$HOME/venvs/euro-office/bin/activate"

export PATH="/usr/local/opt/node@20/bin:$HOME/Qt/6.10.1/macos/bin:$PATH"
export CMAKE_BUILD_PARALLEL_LEVEL=12

unset MAKEFLAGS

python3 make.py
```

The completed payload is expected at:

```text
build_tools/out/mac_64/onlyoffice/desktopeditors
```

The payload must contain at least:

```text
index.html
editors
converter
fonts
providers
Chromium Embedded Framework.framework
ascdocumentscore.framework
hunspell.framework
editors_helper.app
editors_helper (GPU).app
editors_helper (Renderer).app
```

## 2. Build the Xcode application

```bash
compat_derived="$HOME/build/euro-office/xcode-derived-macos10.13"

rm -rf "$compat_derived"

cd desktop-apps/macos

source "$HOME/venvs/euro-office/bin/activate"

export PATH="/usr/local/opt/node@20/bin:$HOME/Qt/6.10.1/macos/bin:$PATH"

unset MAKEFLAGS
set -o pipefail

caffeinate -dimsu \
    xcodebuild \
    -project ONLYOFFICE.xcodeproj \
    -scheme ONLYOFFICE-x86_64 \
    -configuration Release \
    -destination 'generic/platform=macOS' \
    -derivedDataPath "$compat_derived" \
    ARCHS=x86_64 \
    EXCLUDED_ARCHS=arm64 \
    MACOSX_DEPLOYMENT_TARGET=10.13 \
    CODE_SIGN_STYLE=Manual \
    CODE_SIGNING_ALLOWED=YES \
    CODE_SIGNING_REQUIRED=YES \
    CODE_SIGN_IDENTITY=- \
    EXPANDED_CODE_SIGN_IDENTITY=- \
    DEVELOPMENT_TEAM="" \
    PROVISIONING_PROFILE_SPECIFIER="" \
    2>&1 |
    tee "$HOME/build/euro-office/mac64-xcode-release-macos10.13.log"

xcode_rc=$?

printf '\nXcode build exit code: %s\n' "$xcode_rc"
```

Expected completion:

```text
** BUILD SUCCEEDED **
Xcode build exit code: 0
```

The completed application is expected at:

```text
$HOME/build/euro-office/xcode-derived-macos10.13/Build/Products/Release/ONLYOFFICE.app
```

---

# Verification

## Main executable and bundle requirement

```bash
app="$HOME/build/euro-office/xcode-derived-macos10.13/Build/Products/Release/ONLYOFFICE.app"
exe="$app/Contents/MacOS/ONLYOFFICE"

file "$exe"
lipo -archs "$exe"
xcrun vtool -show-build "$exe"

/usr/libexec/PlistBuddy \
    -c 'Print :LSMinimumSystemVersion' \
    "$app/Contents/Info.plist"
```

Expected key results:

```text
Mach-O 64-bit executable x86_64
x86_64
10.13
```

## Signature verification

```bash
codesign \
    --verify \
    --deep \
    --strict \
    --verbose=4 \
    "$app"
```

Expected:

```text
valid on disk
satisfies its Designated Requirement
```

## Architecture-aware minimum-system audit

The final application was audited per Mach-O architecture.

Verified highest minimum versions:

```text
x86_64 -> 10.13
arm64  -> 11.0
```

The ARM records belong only to the universal Sparkle updater components. They do not raise the runtime floor for the Intel application.

The Intel minimum is set by:

```text
Contents/MacOS/ONLYOFFICE
Contents/Frameworks/Chromium Embedded Framework.framework/Versions/A/Chromium Embedded Framework
Contents/Frameworks/Chromium Embedded Framework.framework/Versions/A/Libraries/libEGL.dylib
Contents/Frameworks/Chromium Embedded Framework.framework/Versions/A/Libraries/libGLESv2.dylib
Contents/Frameworks/Chromium Embedded Framework.framework/Versions/A/Libraries/libvk_swiftshader.dylib
```

All of those report macOS `10.13` for their `x86_64` slices.

Nested bundle requirements were also checked:

```text
Sparkle framework and updater bundles -> 10.11
CEF helper applications               -> 10.12
Main ONLYOFFICE application           -> 10.13
```

## Runtime validation

The packaged application was launched and exercised successfully on macOS Catalina `10.15.7`.

Validation included:

- application launch
- creating a document
- opening existing office documents
- saving and reopening
- PDF export
- closing and relaunching

---

# Packaging

## Stage the application

```bash
release_dir="$HOME/build/euro-office/release-macos"
stage="$release_dir/stage"

source_app="$HOME/build/euro-office/xcode-derived-macos10.13/Build/Products/Release/ONLYOFFICE.app"

archive="Euro-Office-DesktopEditors-9.3.1.0-macOS-x86_64-community-preview.zip"

test -d "$source_app" || {
    echo "Compatibility application not found: $source_app"
    exit 1
}

rm -rf "$release_dir"
mkdir -p "$stage"

ditto \
    "$source_app" \
    "$stage/ONLYOFFICE.app"

xattr -dr com.apple.quarantine \
    "$stage/ONLYOFFICE.app" \
    2>/dev/null || true

xattr -dr com.apple.macl \
    "$stage/ONLYOFFICE.app" \
    2>/dev/null || true
```

## Verify the staged copy

```bash
codesign \
    --verify \
    --deep \
    --strict \
    --verbose=2 \
    "$stage/ONLYOFFICE.app"

file \
    "$stage/ONLYOFFICE.app/Contents/MacOS/ONLYOFFICE"

/usr/libexec/PlistBuddy \
    -c 'Print :LSMinimumSystemVersion' \
    "$stage/ONLYOFFICE.app/Contents/Info.plist"
```

## Create the ZIP

```bash
ditto \
    -c \
    -k \
    --sequesterRsrc \
    --keepParent \
    "$stage/ONLYOFFICE.app" \
    "$release_dir/$archive"
```

## Generate and verify the checksum

```bash
cd "$release_dir"

shasum -a 256 "$archive" |
    tee "$archive.sha256"

shasum -a 256 -c "$archive.sha256"

unzip -t "$archive" |
    tail -5

ls -lh "$archive" "$archive.sha256"
```

## Verify the extracted release artefact

```bash
verify_dir="$release_dir/verify"

rm -rf "$verify_dir"
mkdir -p "$verify_dir"

ditto \
    -x \
    -k \
    "$release_dir/$archive" \
    "$verify_dir"

codesign \
    --verify \
    --deep \
    --strict \
    --verbose=2 \
    "$verify_dir/ONLYOFFICE.app"

file \
    "$verify_dir/ONLYOFFICE.app/Contents/MacOS/ONLYOFFICE"

/usr/libexec/PlistBuddy \
    -c 'Print :LSMinimumSystemVersion' \
    "$verify_dir/ONLYOFFICE.app/Contents/Info.plist"
```

---

# Installation

## Verify the archive

Download both files:

```text
Euro-Office-DesktopEditors-9.3.1.0-macOS-x86_64-community-preview.zip
Euro-Office-DesktopEditors-9.3.1.0-macOS-x86_64-community-preview.zip.sha256
```

Verify:

```bash
shasum -a 256 -c \
    Euro-Office-DesktopEditors-9.3.1.0-macOS-x86_64-community-preview.zip.sha256
```

## Install

Extract the ZIP and move:

```text
ONLYOFFICE.app
```

to:

```text
/Applications
```

On first launch, Control-click the application and select **Open** if Gatekeeper displays a warning.

Do not use **Check for Updates**. The embedded Sparkle configuration belongs to the upstream application and is not a Euro-Office update channel.

---

# Patch preservation

Keep source corrections as reviewable patch files rather than committing generated outputs or dependency directories.

A practical layout is:

```text
patches/macos/build-tools.patch
patches/macos/core.patch
patches/macos/desktop-apps.patch
patches/macos/desktop-sdk.patch
```

Generate them from the corresponding repositories:

```bash
mkdir -p patches/macos

git -C build_tools diff \
    > patches/macos/build-tools.patch

git -C core diff \
    > patches/macos/core.patch

git -C desktop-apps diff \
    > patches/macos/desktop-apps.patch

git -C desktop-sdk diff \
    > patches/macos/desktop-sdk.patch
```

Do not commit:

```text
node_modules
DerivedData
build_tools/out
release ZIP contents
temporary signing or audit output
```

Review each patch before publishing it to ensure it contains only intended source changes.
