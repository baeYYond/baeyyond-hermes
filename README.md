# baeYYond Hermes

An Android home for [Hermes Agent](https://github.com/NousResearch/hermes-agent) running on the same phone in
[Termux](https://termux.dev). It opens Hermes's own web app full screen, signs you in by itself, starts Hermes when
it is stopped, and adds what a phone needs: notifications when an agent finishes or needs you while the app is in
the background, nudges delivered by your Hermes pet, shares and downloads, and layouts that follow a foldable as it
folds. Built by [baeYYond](https://github.com/baeYYond) under MetaHumans.

On the phone itself:

- **Shortcuts:** long-press the icon for New chat and your agents; pin any of them to the home screen.
- **Widget:** *Hermes agents* shows who is working, who needs you and who is done; tap a row to open that chat.
- **Quick Settings tile:** *Hermes* says who needs you; one tap opens them.
- **Notifications per agent:** each agent gets its own Replies and Needs-you settings in Android.
- **Haptics:** sends, questions and key presses use Android's own touch feedback.

Nothing is sent or approved by a shortcut, widget, tile or notification tap: they only open the chat.

Download the APK from [Releases](https://github.com/baeYYond/baeyyond-hermes/releases). This repository holds the
releases and this guide; the app's source is not published.

## What you need

- Android 13 or newer.
- **Termux** from [F-Droid](https://f-droid.org/packages/com.termux/) or
  [Termux's GitHub releases](https://github.com/termux/termux-app/releases) (the Play Store build cannot take
  commands from other apps).
- **Hermes Agent installed in Termux**, its gateway run as the termux-services unit `hermes-gateway`, serving the
  Webapp on `http://127.0.0.1:9120`. Tested with Hermes 0.23.6 on a Galaxy Z Fold 8 Ultra.
- In Termux: `pkg install termux-services python termux-api` (termux-api is optional: it lets the helper hold a
  wake lock so Android does not stop Termux while the app waits for Hermes).

## Install

1. **Let Termux take commands from the app.** In Termux:
   ```sh
   mkdir -p ~/.termux && echo 'allow-external-apps=true' >> ~/.termux/termux.properties
   termux-reload-settings
   ```
   Keep this line if you later restyle Termux: without it every call from the app fails with
   *RunCommandService requires allow-external-apps property*.
2. **Install the helper** (`byh-bridge`, attached to every release). In Termux, from the folder you downloaded it to:
   ```sh
   install -m 0755 byh-bridge "$PREFIX/bin/byh-bridge"
   byh-bridge engine-status && echo ok
   ```
   The app only talks to Hermes through this helper: it asks the gateway's local control socket for a one-use
   sign-in link, starts `hermes-gateway` with `sv up` when it is down, and logs one line per call to
   `~/.fold-kit/log/byh.log`.
3. **Install the APK.** Check it first: `sha256sum baeyyond-hermes.apk` must match `SHA256SUMS` in the release.
   Then open it on the phone and allow the install.
4. **Allow the app to run commands in Termux:** Settings → Apps → baeYYond Hermes → Permissions → Additional
   permissions → *Run commands in Termux environment* → Allow.
5. Open **baeYYond Hermes**. The first start can take up to a minute if Hermes was stopped.

## Privacy

Everything stays on the phone: the app talks only to Termux (through Android's `RUN_COMMAND`) and to Hermes on
`127.0.0.1`. It sends nothing anywhere else and collects nothing. Notifications are read from your local Hermes.

## Updates

Install a newer APK from Releases over the old one (same signing key, so your sign-in and settings stay). The app's
built-in update offer reads releases staged on the phone by the maintainer's own build; on other phones it stays
quiet.

## Troubleshooting

- *"Hermes did not start. Open Termux once"*: open Termux, run `sv status hermes-gateway`, then Try again. Read
  `~/.fold-kit/log/byh.log` for the helper's exit codes.
- The app asks for the Termux permission again: repeat step 4.

## Licence

Apache License 2.0, see [LICENSE](LICENSE).
