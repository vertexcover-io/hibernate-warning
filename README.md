# hibernate-warning

A small Mac menu bar app. It pops up a box in the middle of every screen shortly before a Mac on
low battery hibernates. The box has no close button, but you can drag it out of the way. It goes
away when you plug in.

## Install

Needs macOS 13 or later, on Apple silicon or Intel.

1. Download [hibernate-warning.dmg](https://github.com/kgritesh/hibernate-warning/releases/latest/download/hibernate-warning.dmg).
2. Open it and drag **Hibernate Warning** into Applications.
3. Open the app. macOS blocks it the first time, because it is not notarized by Apple.
4. Go to **System Settings → Privacy & Security**, scroll down, and click **Open Anyway**.

It starts at login from then on. The menu bar icon lets you change the warning level (2, 3, 5 or
10%), turn the sound or start at login off, and test the box.

## How it behaves

- It checks the battery every 10 seconds and warns at 2% by default.
- A 2-second sound plays when the box appears, then every minute until you plug in. A muted Mac
  stays silent.
- "2-3 minutes" is an estimate. macOS does not announce when it will hibernate. On the Mac this was
  built for, it slept at 1% and lost about 1% every 4 minutes. A heavy load drains faster.
- The box does not take the keyboard, so you can still save your work.

## Build and release

`./build.sh 1.0.0` makes `build/hibernate-warning.dmg`. It needs Xcode or its command line tools.

To release, open **Actions → Release → Run workflow** on GitHub. Choose patch, minor or major, or type
an exact version. GitHub builds the DMG and publishes the release. From a terminal:

```bash
gh workflow run release.yml -f bump=patch
gh workflow run release.yml -f version=1.2.0
```
