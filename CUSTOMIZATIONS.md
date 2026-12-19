# Android 2.0 ambient-home variant

This branch integrates upstream Free My TV 2.0, tag `v2.0.0`.
It preserves upstream's features and safety checks while adapting the Android home screen.
This is an independent customization, not an official release. The original license and credits apply.
LG webOS and Samsung Tizen keep their upstream 2.0 behavior; the custom interface applies to Android.

## Customizations retained

- Six app shortcuts visible together, with horizontal scrolling to the rest. Low-memory TVs keep a nine-app cap. Existing shelf order and editing controls are retained.
- Recommendations stay visible while the app shelf is focused. Up and Down move focus between
  recommendations and apps without clearing the scene or resetting the selected background palette.
  The app shelf stays close to the recommendation metadata; the drawer and app-sheet transitions remain.
- Fixed dark recommendation background with soft edge colors from the selected title. Palette changes
  crossfade, and late image loads retain the selected title instead of resetting to the first one.
  This is an on-screen effect, not control of physical Ambilight LEDs.
- A screensaver submenu selects the original TV saver (Google/Chromecast Backdrop on the tested Philips)
  or Free My TV. The Preview row previews Free My TV. Selection is preserved by startup verification.
  An explicit TV selection wins; without one, upstream's `screensaver=false` setting is respected.

## Upstream functionality retained

Expandable recommendation cards and posters, up to six picks per tab, service filtering, Continue Watching,
Now Playing, the native personal-photo importer, TMDB key entry, Sleep Timer, manual update checks,
remote support, and upstream performance and recovery changes remain present. Clock and Continue Watching
retain their original modes; the custom reveal and fixed dark glow apply to the recommendations mode.
These features keep their original permissions, opt-in settings and device limitations.
No new cloud-gallery provider or account integration has been added.

## Safe updates

Keep `config.properties` and `freemytv.keystore` backed up privately. An in-place Android update using the
same application ID (`io.freemytv`) and signing key normally preserves app preferences, shelf order and mode state.
Do not uninstall or clear app data to work around a signature mismatch; doing so removes settings.
An official APK has a different signing identity and cannot merge these customizations into this build.

To incorporate a future upstream release, merge its code into this branch, resolve conflicts, run the
project checks and build with the same key. Increase `android:versionCode` for each distributed update.

```sh
git remote add upstream https://github.com/simbasjungles/free-my-tv.git # once
git fetch upstream
git merge upstream/main
./tools/check.sh
adb install -r FreeMyTV.apk
```

The customized build checks upstream releases weekly and announces a newer version once. The official
APK is signed with a different key, so a new release must be integrated, rebuilt and signed with the
same private key before updating this installation. It does not install upstream APKs automatically.

## Privacy and distribution

Only source, translations and documentation are published. There are no personal photos, cloud-gallery
experiments, credentials, private configuration, signing keys or personalized APKs in this branch.
The native photo feature remains available but carries no bundled personal images.
A personalized APK may contain the locally configured TMDB key: keep it private.
Other people must use their own settings and signing key when building this source.

## Validation

The Android build and APK signature verification passed, as did all 26 translation catalogues
(362 keys), LG/Samsung package builds and the project ES5/CSS compatibility checks.
On one Philips Android TV 11, the update preserved the nine-app order and the selected Google saver.
The selected recommendation changed the background palette and expanded its card; compact spacing
and the saver selector were checked visually. Both saver choices were verified through Android's
saved setting, ending with Google/Chromecast selected. No blanket compatibility or playback-performance
improvement is claimed.
The earlier installed APK and private configuration/key backup remain outside the repository.

### Persistent recommendations (1.3-custom.2)

Recommendations now remain visible when Down moves focus to the app shelf; the selected recommendation's
palette remains unchanged. The drawer and All Apps transitions keep their existing behavior.
The Android build, signature and complete project checks passed again. The navigation change was installed
and visually tested on a second Philips Google TV running Android 14. Background sample pixels were
unchanged before and after moving from a recommendation to the apps. After the owner's subsequent approval,
the original Android 11 TV was also updated to 1.3-custom.2 and passed the same navigation/background check.
Free My TV was verified as the HOME handler on both devices, with the same nine shortcuts. Both retain their
original Google screensaver, with a five-minute idle timeout; the Android 14 Google saver was observed starting
on inactivity. Device addresses and private configuration are not published.

### Android 2.0 custom validation

The 2.0-custom.1 build was installed and visually checked on Philips Android TV 11 and Google TV 14. Six tiles display at once and navigation reaches the ninth shortcut. The selected Google saver remains configured and the weekly update check remains scheduled. Android unit checks passed except the Windows-incompatible settings tool test; the web checks and translation checks passed.
