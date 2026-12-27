# Hibernate Warning

Your Mac goes dark at low battery with almost no notice. This menu bar app gives you a few minutes
to plug in or save your work.

<img src="screenshot.png" alt="A dark box that says: Plug in now! Battery at 2%. Your Mac will hibernate in about 2-3 minutes. Save your work." width="480">

**[Download for Mac](https://github.com/vertexcover-io/hibernate-warning/releases/latest/download/hibernate-warning.dmg)**
(free, macOS 13 or later, Apple silicon and Intel)

## What it does

- **Hard to miss.** At 2% battery, a box appears in the middle of every screen, over full-screen
  apps too.
- **No close button.** It goes away when you plug in. You can drag it aside.
- **Lets you finish.** It does not take the keyboard, so you can keep typing and save.
- **Makes a sound.** It plays for 2 seconds, then again every minute until you plug in.

## Install

1. Open the DMG and drag **Hibernate Warning** into Applications.
2. Open the app. macOS will block it the first time.
3. Go to **System Settings → Privacy & Security**, scroll down, and click **Open Anyway**.

macOS blocks it because the app is not notarized, which needs a paid Apple developer account. The
source is one file, [hibernate-warning.swift](hibernate-warning.swift), so you can read it or
[build it yourself](#build-it-yourself).

To check that it works, click the battery icon in the menu bar and choose **Test for 10 seconds**.

## Settings

Click the menu bar icon.

| Setting | Default | Choices |
| --- | --- | --- |
| Warn at | 2% | 2, 3, 5 or 10% |
| Play sound | On | On or off |
| Start at login | On | On or off |

Quit and the warning level are locked while a real warning is showing.

## Good to know

- **The time is an estimate.** macOS does not say when it will hibernate. On the Mac this was built
  for, it slept at 1% and lost about 1% every 4 minutes. If your warning comes too late, choose a
  higher level.
- **The sound follows your volume.** A muted Mac shows the box without a sound.
- **It stays on your Mac.** The app makes no network requests.

To uninstall, turn off **Start at login**, quit, and move the app to the Trash.

## Build it yourself

You need Xcode or its command line tools.

```bash
git clone https://github.com/vertexcover-io/hibernate-warning.git
cd hibernate-warning
./build.sh 1.0.0
```

This makes `build/hibernate-warning.dmg`.

## Release a new version

On GitHub, open **Actions → Release → Run workflow**. Choose patch, minor or major, or type an exact
version. GitHub builds the DMG and publishes it. From a terminal:

```bash
gh workflow run release.yml -f bump=patch
gh workflow run release.yml -f version=1.2.0
```

---

Written by an AI agent. [PROMPT.md](PROMPT.md) has the prompts.
