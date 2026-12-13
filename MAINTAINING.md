# Maintaining i2pd-hardened for Android

This file covers what this repository changes in the PurpleI2P i2pd Android app and why, and how to
update it. It is written so that someone new, a person or an AI reviewer, can do an update without
asking. The fixes themselves live in the core, `kidulinim/i2pd-hardened`. Its
[MAINTAINING.md](https://github.com/kidulinim/i2pd-hardened/blob/hardened/MAINTAINING.md) holds
the general rules: the model, pushing, criteria and `ci-evidence`. They apply here too.

## The model

- Branch `hardened` holds an upstream app release tag (named in `.hardened/upstream-base`) with our
  commits on top. The history is linear. `git log --oneline <base>..hardened` lists everything we
  changed.
- The submodule `binary/jni/i2pd` is the core: `kidulinim/i2pd-hardened`, always at a commit that
  carries one of its release tags (`<i2pd version>-hardened<n>`).
- An app release is a tag equal to `versionName`, e.g. `3.0.0-hardened1`. CI builds the arm64 APK,
  signs it and creates the GitHub release.

## Our commits

| Commit subject | What it changes | On an upstream rebase |
|---|---|---|
| i2pd-hardened: core from kidulinim/i2pd-hardened, own id and name, arm64 only | `.gitmodules` (url, `branch = hardened`), the submodule, `app/build.gradle.kts` (applicationId, versionCode/versionName, ABI split), `native/build.gradle.kts` (abiFilters), `strings.xml` (app_name), `AboutScreens.kt` (SOURCE_URL) | keep; take upstream's other changes in these files |
| CI: signed arm64 APK and release on tag; upstream check; upstream's workflow disabled | `.github/workflows/hardened.yml`, `upstream-check.yml`, `android.yml` → `android.yml-disabled`, `.hardened/upstream-base` | keep; port upstream's build changes (see procedure B) |
| CI: record every run on the ci-evidence branch | the `CI evidence` job, `.hardened/ci-evidence.sh` (same file as in the core), `.hardened/evidence-markers` | keep |
| core: i2pd-hardened … | the submodule commit | after a rebase, one commit that sets the latest core release |
| HARDENED.md …, MAINTAINING.md … | docs | keep, update |

## What must never change

- **The application id** `io.github.kidulinim.i2pd.hardened`. A new id is a different app: phones
  would not update, users would have to reinstall and restore.
- **The signing key.** It lives in the secrets `ANDROID_KEYSTORE_BASE64` and
  `ANDROID_KEYSTORE_PASSWORD` (the alias, `i2pd-hardened`, is the default of the repository
  variable `ANDROID_KEY_ALIAS`), and the owner keeps an encrypted copy.
  Android installs an update only if it is signed with the same key, and every release states the
  certificate's SHA-256. CI compares every signed APK's certificate with
  `.hardened/signing-cert.sha256` and fails on any other. If the secrets break, restore them from
  the owner's copy. Never make a
  new key.
- **No secret holds a value that appears in logs** (the alias, the repository name, a version):
  GitHub replaces every secret's value with `***` in all logs and step names, and the CI
  evidence markers stop matching.
- **versionCode only goes up.** It is upstream's versionCode + 10 × n for `<upstream>-hardened<n>`
  (3.0.0-hardened1 = 3000010, -hardened2 = 3000020). The arm64 APK adds 3. Android refuses an
  update whose code is not higher.

## Setup

```sh
git clone --recurse-submodules https://github.com/kidulinim/i2pd-hardened-android.git
cd i2pd-hardened-android
git remote add upstream https://github.com/PurpleI2P/i2pd-android.git
git fetch upstream --tags      # never push upstream's tags or branches
```

Build locally (JDK 17+, Android SDK with the NDK version from `gradle/libs.versions.toml`):

```sh
export ANDROID_HOME=<sdk> ANDROID_NDK_HOME=$ANDROID_HOME/ndk/<ndk version>
binary/jni/fetch_deps.sh && binary/jni/build_openssl.sh arm64
./gradlew assembleRelease testDebugUnitTest lintRelease   # unsigned without keystore.properties
```

## The core: a new release of i2pd-hardened

The weekly `upstream check` opens an issue when the core has a release newer than the submodule.
Here TAG is the core's release tag, e.g. `3.0.0.1-hardened2`.

1. `git checkout -b update/core-TAG origin/hardened`
2. `git -C binary/jni/i2pd fetch origin --tags && git -C binary/jni/i2pd checkout TAG`
3. In `app/build.gradle.kts`, raise `versionName` to `<app version>-hardened<n+1>` and
   `versionCode` by 10.
4. `git add binary/jni/i2pd app/build.gradle.kts && git commit -m "core: i2pd-hardened TAG"`.
   In the message, say what the core release brings (its HARDENED.md / changelog).
5. `git push origin update/core-TAG`. CI runs on `update/*` branches too. Check `ci-evidence`:
   `overall: success`, and in the log of `Build the arm64 APK` the line
   `i2pd-hardened core: <commit of TAG>`.
6. `git push origin update/core-TAG:hardened`, a fast-forward.
7. Release: `git tag -a <versionName> -m "i2pd-hardened Android <versionName>" <commit> && git push origin <versionName>`.
   Check `ci-evidence` and the release page. The certificate's SHA-256 must be the same as in the
   previous releases.

## Procedure B: a new upstream app release

The weekly `upstream check` opens an issue when PurpleI2P releases a newer app. Below, OLD is the
current base and NEW is the new tag.

1. If NEW's submodule points to an i2pd newer than our core's base, update the core first (its
   MAINTAINING.md, procedure B). Its new release is what this app will use.
2. Make sure the current head is tagged (`git tag --points-at origin/hardened`). If not, tag and
   push `archive/<OLD>-<yyyymmdd>`.
3. Move our commits onto NEW, oldest first:
   ```sh
   git log --reverse --format='%H %s' OLD..origin/hardened
   git checkout -b update/NEW NEW
   git cherry-pick <our commits except the "core: …" ones> ...
   ```
   Expected conflicts:
   - `app/build.gradle.kts`: take NEW's versionCode V and versionName, then put ours back:
     the applicationId, `versionName = "NEW-hardened1"`, `versionCode = V + 10`, the arm64-only
     split;
   - `native/build.gradle.kts`: abiFilters `arm64-v8a`;
   - the submodule: keep ours;
   - `.gitmodules`, `strings.xml`, `AboutScreens.kt`, README: our values on top of NEW's text.
4. Compare upstream's build with ours:
   `git diff OLD NEW -- .github/workflows/android.yml binary/jni gradle/libs.versions.toml`.
   Port into `hardened.yml` what affects the build: NDK/SDK steps, scripts, Java version.
   `hardened.yml` builds OpenSSL only for arm64 (`build_openssl.sh arm64`).
5. Set the submodule to the latest core release (the commit "core: i2pd-hardened TAG", as above).
   Update `.hardened/upstream-base` to `NEW <commit of NEW>`, and update HARDENED.md and this file.
6. Build locally, then `git push origin update/NEW` and check `ci-evidence`: `overall: success`,
   with the application id, the label and `arm64-v8a` in the log.
7. Replace `hardened`: `git push --force-with-lease=hardened:<old head sha> origin update/NEW:hardened`
8. Release `NEW-hardened1` as in step 7 of the core procedure.

## Reading CI

As in the core's MAINTAINING.md, with this repository's URL:

```sh
git fetch https://github.com/kidulinim/i2pd-hardened-android.git ci-evidence
git show FETCH_HEAD:STATUS.md | head -20
git show FETCH_HEAD:runs/<sha>/<run id>-<attempt>/result.txt
git show 'FETCH_HEAD:runs/<sha>/<run id>-<attempt>/Build_the_arm64_APK.log'
```

On release tags, the markers also require the APK to be signed with the pinned certificate
(`Verifies`, `OK: APK signed with the pinned certificate`).

A tag whose release failed stays (rule 7 of the core's MAINTAINING.md): the fix goes out as the next
`-hardened<n>`. So 3.0.0-hardened1 has no release; its run (49098403948) failed because
apksigner from build-tools 37 names the signer differently, which the check now handles.
