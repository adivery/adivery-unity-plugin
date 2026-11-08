---
name: release-plugin
description: >-
  Build Adivery.unitypackage (the actual customer-facing Unity plugin
  package — just Assets/Adivery's C# source, no AAR, no Gradle templates)
  AND the sample app APK (AdiverySample.apk), and publish both as assets of
  the plugin's own numbered vX.Y.Z GitHub release. Use when the user asks
  to "release the plugin", "build Adivery.unitypackage", "cut a new plugin
  release", or similar. Every run builds and attaches the sample APK too.
  The standalone rolling sample release is a separate flow (see
  release-sample). Every run creates a brand-new numbered release (never a
  rolling/mutable tag), so it always drafts first and asks before
  publishing. Flow: preflight checks → batchmode package export → verify
  package contents → batchmode sample APK build → the user tries the sample
  on a real device → publish both as a draft release → human confirms →
  publish.
---

# Release the plugin package

This skill builds `Adivery.unitypackage` — the package customers actually
import (`Assets/Adivery/*.cs` only) — and publishes it as the plugin's own
numbered release on GitHub. Every run also builds the sample app
(`source/plugin`'s `MainScene`, `com.adivery.unitysample`) for Android and
attaches the APK as `AdiverySample.apk` to the same release, so each
`vX.Y.Z` ships a sample built from exactly the same commit. The separate
`release-sample` skill (rolling `sample-latest` tag) still exists for
refreshing the sample on its own; this skill does not touch that tag.
Sample build script: `source/plugin/Assets/Editor/BuildScripts/AdiverySampleBuild.cs`
(`-executeMethod AdiverySampleBuild.BuildAndroid`).

Repo: `adivery/adivery-unity-plugin` (origin: `https://github.com/adivery/adivery-unity-plugin.git`)
Unity project used only to *export* the package (not built/compiled for a
platform): `source/plugin`
Exported path scope: `Assets/Adivery` — confirmed against the actual
contents of the real, currently-published `v4.8.5` release (a
`.unitypackage` is a gzipped tarball of `<guid>/{asset,asset.meta,pathname}`
entries — extract and read `pathname` to verify). It contains exactly
`Assets/Adivery/` and its files, nothing else — no `.aar`, no
`Assets/Plugins/Android/*`. Don't add other paths to the export without
re-verifying against a real release first; the version of this in
`build.gradle`'s `exportPackage` task additionally lists
`Assets/Plugins/Android/adivery-sdk.aar`, which has never existed
anywhere in this repo — don't copy that path into this skill.

## Hard rules

- **Never kill a running Unity Editor.** If the project is already open
  (locked), STOP and ask the user to close it themselves — they may have
  unsaved changes open. Do not `kill`/`pkill` Unity on their behalf even if
  it looks idle.
- **Every run is a new numbered release — always draft first, always ask
  before publishing.** Unlike `release-sample`'s rolling `sample-latest`
  tag, `vX.Y.Z` here is a real, permanent, customer-facing release. There
  is no "just update the asset, no confirmation needed" path — every
  single run needs the human gate before draft → published.
- **Never silently overwrite an already-published numbered release.** If
  `vX.Y.Z` already exists and is *not* a draft, STOP — see STOP conditions.
- If any STOP condition below is hit, halt and report — do not work around it.

## STOP conditions (halt and report before doing anything)

- The project is already open in a running Unity Editor (a live lock on
  `source/plugin/Temp/UnityLockfile`) — ask the user to close it.
- No Unity Editor install matching `source/plugin/ProjectSettings/ProjectVersion.txt` found under `~/Unity/Hub/Editor/`.
- No usable Android SDK (`ANDROID_HOME`, or `sdk.dir` in `local.properties`) — needed for the sample APK.
- `launcherTemplate.gradle` lacks `unityStreamingAssets.tokenize` (regressed
  to the old `noCompress` format), or `ProjectSettings.asset` lacks
  `useCustomLauncherGradleManifest: 1` (Custom Launcher Gradle Template
  off, so the APK would silently miss the real SDK). Report; don't fix here.
- The sample APK build exits non-zero or produces a missing/empty APK.
- No real device is connected for Phase 1c, the sample crashes on it, or
  the user doesn't confirm it works.
- `source/plugin/Assets/Plugins/Android/launcherTemplate.gradle` doesn't
  contain a `com.adivery:sdk:X.Y.Z` line to extract the version from.
- The release tag `vX.Y.Z` (derived from that version) already exists **and
  is not a draft** — this version has already been published. Don't
  overwrite it; report it and ask the user whether the version genuinely
  needs bumping first, or whether they intend to re-publish under the same
  number (unusual — confirm explicitly before doing that).
- The batchmode export exits non-zero, or no `.unitypackage` ends up at the
  expected path, or it's empty.
- The exported package's contents don't match `Assets/Adivery`'s current
  file list when you extract and check it (see Phase 1 verification) —
  something's wrong with the export, don't publish a broken package.
- `gh auth status` fails.
- `git status --short` shows uncommitted changes unrelated to this skill's
  own build artifacts — surface them and ask before continuing (never
  commit on the user's behalf here; this skill doesn't need to).

---

## Phase 0 — Preflight

```bash
cd /path/to/adivery-unity-plugin   # repo root

# 1. Version this build targets, and the tag it maps to.
VERSION=$(grep -oP "com\.adivery:sdk:\K[0-9A-Za-z.+-]+" source/plugin/Assets/Plugins/Android/launcherTemplate.gradle)
TAG="v$VERSION"
echo "Building Adivery.unitypackage for SDK $VERSION -> release tag $TAG"

# 2. Does this tag already exist? Decides whether we can proceed at all.
if gh release view "$TAG" --repo adivery/adivery-unity-plugin --json isDraft -q .isDraft 2>/dev/null | grep -q "^false$"; then
  echo "STOP: $TAG already exists and is published — this version was already released"
elif gh release view "$TAG" --repo adivery/adivery-unity-plugin >/dev/null 2>&1; then
  echo "$TAG exists as a draft — will update it"
else
  echo "No release $TAG yet — will create it as a draft"
fi

# 3. Resolve the matching Unity Editor
UNITY_VERSION=$(awk '{print $2}' source/plugin/ProjectSettings/ProjectVersion.txt | head -1)
UNITY_EXE="$HOME/Unity/Hub/Editor/$UNITY_VERSION/Editor/Unity"
[ -x "$UNITY_EXE" ] && echo "Unity: $UNITY_EXE" || echo "STOP: Unity $UNITY_VERSION not installed at $UNITY_EXE"

# 4. Project must not already be open in an Editor
if [ -e source/plugin/Temp/UnityLockfile ] && fuser source/plugin/Temp/UnityLockfile >/dev/null 2>&1; then
  echo "STOP: source/plugin is open in a running Unity Editor — ask the user to close it first"
fi

# 5. Sample-build guards (see STOP conditions)
grep -q "unityStreamingAssets.tokenize" source/plugin/Assets/Plugins/Android/launcherTemplate.gradle \
  || echo "STOP: launcherTemplate.gradle has regressed to the old noCompress format"
grep -q "useCustomLauncherGradleManifest: 1" source/plugin/ProjectSettings/ProjectSettings.asset \
  || echo "STOP: Custom Launcher Gradle Template is OFF in ProjectSettings.asset"
ANDROID_HOME="${ANDROID_HOME:-$(grep sdk.dir local.properties 2>/dev/null | cut -d= -f2-)}"
[ -d "$ANDROID_HOME" ] && echo "ANDROID_HOME: $ANDROID_HOME" || echo "STOP: no usable Android SDK found"

# 5b. GitHub auth
gh auth status

# 6. Working tree
git status --short
```

Report the SDK version, the tag, whether it already exists (and as what),
and the Unity path, before proceeding.

## Phase 1 — Build and verify the package

```bash
WORKDIR=$(mktemp -d)
PACKAGE="$WORKDIR/Adivery.unitypackage"
LOG="$WORKDIR/export.log"

"$UNITY_EXE" -batchmode -nographics \
  -projectPath source/plugin \
  -logFile "$LOG" \
  -exportPackage Assets/Adivery "$PACKAGE" \
  -quit
echo "exit: $?"   # STOP if non-zero — tail "$LOG" and report the failure

ls -la "$PACKAGE"   # STOP if missing/zero bytes

# Verify the package actually contains what it should, not a silent
# partial/empty export. A .unitypackage is a gzipped tar of
# <guid>/{asset,asset.meta,pathname} entries.
mkdir "$WORKDIR/verify"
tar -xzf "$PACKAGE" -C "$WORKDIR/verify"
PACKAGED_PATHS=$(for d in "$WORKDIR"/verify/*/; do
  [ -f "$d/pathname" ] && cat "$d/pathname"
done | sort)
EXPECTED_PATHS=$(find source/plugin/Assets/Adivery -type f -name "*.cs" | sed 's#source/plugin/#Assets/#' | sort)
echo "$PACKAGED_PATHS"
diff <(echo "$PACKAGED_PATHS" | grep '\.cs$') <(echo "$EXPECTED_PATHS") \
  && echo "Package contents match Assets/Adivery — OK" \
  || echo "STOP: packaged .cs files don't match Assets/Adivery's current contents"
```

## Phase 1b — Build the sample APK

Same commit, same Unity project as the package export above.

```bash
export ANDROID_HOME ANDROID_SDK_ROOT="$ANDROID_HOME"
APK="$WORKDIR/AdiverySample.apk"

ADIVERY_SAMPLE_BUILD_OUTPUT="$APK" "$UNITY_EXE" -batchmode -nographics \
  -projectPath source/plugin \
  -logFile "$WORKDIR/build.log" \
  -executeMethod AdiverySampleBuild.BuildAndroid \
  -quit
echo "exit: $?"   # STOP if non-zero — tail "$WORKDIR/build.log" and report

ls -la "$APK"      # STOP if missing/zero bytes
```

## Phase 1c — Run the sample on a real device (mandatory gate)

Install the exact APK from Phase 1b, the one that gets attached, and have
the user try it before anything is drafted:

```bash
adb devices -l     # STOP if no device is listed: ask the user to connect one. Never skip this gate.
adb install -r "$APK"
adb shell dumpsys window | grep -E "isKeyguardShowing"   # must be false
adb logcat -c
adb shell am start -W -n com.adivery.unitysample/com.unity3d.player.UnityPlayerGameActivity
```

Ask the user to tap through each format the sample offers, native
included, and watch the log meanwhile:

```bash
adb logcat -d -s Unity:V    # the sample's Debug.Log lines: "start called", "<Format> loaded", errors
adb logcat -d -b crash      # must be empty: a FATAL EXCEPTION is a STOP
```

**Wait for the user's explicit "it works, continue"** before Phase 2.

- **Wireless ADB:** the batchmode build restarts the adb server, so a
  wireless device drops for a few seconds after Phase 1b. Wait for
  `adb devices` to list it again before giving up.
- **Locked phone:** the app pauses before `Start()`. Wake it with
  `adb shell input keyevent KEYCODE_WAKEUP` and ask the user to unlock.
- `new-plugin-version`'s "4c. Device run" lists what looks like a failure
  but isn't (batched callbacks, no SDK logging in release builds).

## Phase 2 — Publish to GitHub

Assets: `Adivery.unitypackage` and `AdiverySample.apk`. The package name
matches the existing convention (`build.gradle`'s `exportPath`, and the
docs' download link `.../releases/latest/download/Adivery.unitypackage`).

**Always create as a draft first** — there is no non-interactive path here,
every tag is new:

```bash
# Alpha/beta SDK versions (4.10.0-alpha.1) are released like any other: a normal
# release that becomes Latest. Don't add --prerelease.
gh release create "$TAG" \
  --repo adivery/adivery-unity-plugin \
  --title "$TAG" \
  --notes "Adivery Unity plugin package for SDK version $VERSION." \
  --draft \
  "$PACKAGE#Adivery.unitypackage" \
  "$APK#AdiverySample.apk"
```

(If `$TAG` already existed as a draft per Phase 0, use
`gh release upload "$TAG" "$PACKAGE#Adivery.unitypackage" "$APK#AdiverySample.apk" --repo adivery/adivery-unity-plugin --clobber`
to replace its assets instead of creating a new release.)

Show the user the draft URL and the placeholder release notes, and ask
them to:
1. Confirm or rewrite the release notes (a real changelog, not just the
   placeholder — this is customer-facing).
2. Confirm publishing.

Only on confirmation:

```bash
gh release edit "$TAG" --repo adivery/adivery-unity-plugin --draft=false --latest
```

`--latest` makes this release the repo's Latest (what
`.../releases/latest/download/Adivery.unitypackage` serves), including
alpha/beta versions.

---

## Final report

Summarize: the SDK version, the release URL, the asset names
(`Adivery.unitypackage`, `AdiverySample.apk`), and confirmation the package's contents were
verified against `Assets/Adivery`. Note the local `$WORKDIR` path and that
it's safe to delete afterward.
