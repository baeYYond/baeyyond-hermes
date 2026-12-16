# baeYYond Hermes

An Android home for [Hermes Agent](https://github.com/NousResearch/hermes-agent) running on the same phone in
[Termux](https://termux.dev). It opens Hermes's own web app full screen, signs you in by itself, starts Hermes when
it is stopped, and adds what a phone needs: notifications when an agent finishes or needs you while the app is in
the background, nudges delivered by your Hermes pet, shares and downloads, and layouts that follow a foldable as it
folds. Built by [baeYYond](https://github.com/baeYYond) under MetaHumans.

> **Independent community app, not affiliated with or endorsed by Nous Research.** Hermes Agent is a project of
> Nous Research. For the official app, see
> [Hermes Agent by Nous Research on Google Play](https://play.google.com/store/apps/details?id=ai.nousresearch.hermes.mobile):
> it runs your agent on Hermes Cloud or connects to your own host (home Wi-Fi, Tailscale, HTTPS or SSH).
> baeYYond Hermes is for running Hermes on the phone itself, in Termux.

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

- An arm64 Android phone with Android 13 or newer and about 2 GB free.
- **Termux** from [F-Droid](https://f-droid.org/packages/com.termux/) or
  [Termux's GitHub releases](https://github.com/termux/termux-app/releases). The Play Store build cannot take
  commands from other apps.
- An account with a model provider for Hermes to talk to (chosen in `hermes setup`).

Tested with Hermes 0.23.6 (canary) on a Galaxy Z Fold 8 Ultra.

## Install

Every command below is typed in Termux.

1. **Install Hermes Agent** from its signed Termux repository (full page:
   [Android / Termux](https://hermesagent.com/docs/getting-started/termux)):
   ```sh
   pkg upgrade -y
   pkg install curl gnupg
   mkdir -p "$PREFIX/etc/apt/keyrings"
   curl -fsSL https://hermes-assets.nousresearch.com/releases/termux/canary/key.asc \
     -o "$PREFIX/etc/apt/keyrings/hermes-agent.asc"
   gpg --show-keys --with-fingerprint "$PREFIX/etc/apt/keyrings/hermes-agent.asc"
   ```
   The fingerprint under `pub` must read `C572 B5FD D1A2 9CCF A9A9 12B6 840B 0848 E139 156D`. If it differs, stop.
   On a narrow screen it wraps onto a second line. Ignore the `sub` line under it (`1E14 903D …`): that is the
   key's encryption subkey and is expected to differ.
   ```sh
   mkdir -p "$PREFIX/etc/apt/sources.list.d"
   R=https://hermes-assets.nousresearch.com/releases/termux/canary
   echo "deb [signed-by=$PREFIX/etc/apt/keyrings/hermes-agent.asc] $R hermes-canary main" \
     > "$PREFIX/etc/apt/sources.list.d/hermes-agent.list"
   cat "$PREFIX/etc/apt/sources.list.d/hermes-agent.list"
   pkg update
   pkg install hermes-agent
   hermes setup
   hermes config set webapp.enabled true
   hermes webapp --build-only
   ```
   The last command builds Hermes's web app once (it is not shipped prebuilt). It downloads its JavaScript
   packages and takes several minutes; keep Termux open until it finishes.
2. **Run Hermes as a background service**, so the app can start it and Android keeps it alive:
   ```sh
   pkg install termux-services termux-api python
   ```
   (`python` is for the app's helper in step 5; Hermes brings its own.)
   Close Termux completely (swipe it away, or type `exit` in every session) and open it again, so the service
   manager starts. Then:
   ```sh
   S="$PREFIX/var/service/hermes-gateway"
   mkdir -p "$S/log"
   printf '%s\n' '#!/data/data/com.termux/files/usr/bin/sh' \
     '(timeout 10 termux-wake-lock >/dev/null 2>&1 &)' \
     'exec hermes gateway run --replace 2>&1' > "$S/run"
   printf '%s\n' '#!/data/data/com.termux/files/usr/bin/sh' \
     'mkdir -p "$PREFIX/var/log/sv/hermes-gateway"' \
     'exec svlogd -tt "$PREFIX/var/log/sv/hermes-gateway"' > "$S/log/run"
   chmod 0755 "$S/run" "$S/log/run"
   sv-enable hermes-gateway
   sv up hermes-gateway
   ```
   After a few seconds `sv status hermes-gateway` should say `run:`.
3. **Let Termux take commands from the app:**
   ```sh
   mkdir -p ~/.termux && echo 'allow-external-apps=true' >> ~/.termux/termux.properties
   termux-reload-settings
   ```
   Keep this line if you later restyle Termux: without it every call from the app fails with
   *RunCommandService requires allow-external-apps property*.
4. **Download the release files** from the latest [release](https://github.com/baeYYond/baeyyond-hermes/releases)
   into one folder (your phone's Download folder is fine): `baeyyond-hermes.apk`, `byh-bridge`,
   `byh-extras.tar.gz` and `SHA256SUMS`. Then let Termux see that folder and check the files:
   ```sh
   termux-setup-storage
   cd ~/storage/downloads
   sha256sum -c --ignore-missing SHA256SUMS
   ```
   Every line must end in `OK`.
5. **Install the helper**, which is how the app talks to Hermes:
   ```sh
   install -m 0755 byh-bridge "$PREFIX/bin/byh-bridge"
   byh-bridge engine-status && echo ok
   ```
   It asks Hermes's local control socket for a one-use sign-in link, starts `hermes-gateway` with `sv up` when it
   is down, and logs one line per call to `~/.fold-kit/log/byh.log`.
6. **Optional: phone layout and Shiva's nudges.** In the same folder:
   ```sh
   byh-bridge extras
   ```
   That installs both. To let agents send nudges, also run:
   ```sh
   hermes plugins enable byh-nudge
   sv restart hermes-gateway
   ```
   **Known issue (Hermes 0.23.6 canary on Termux):** on a fresh install, `hermes plugins enable` re-syncs Hermes's
   Python environment and fails while building `watchfiles` from source (*Target triple not supported by rustup:
   aarch64-unknown-linux-android*). Nothing is changed when it fails. The phone layout works without it; nudges
   wait for a Hermes fix.
   The layout hides Hermes's computer-only controls (terminal pane, desktop tabs, window controls) inside the app
   only. `byh-nudge` lets agents send you short nudges; turn on your Hermes pet in Appearance for speech bubbles,
   otherwise they show as notices. Undo with `byh-bridge extras --remove`.
7. **Install the APK:** open `baeyyond-hermes.apk` from your Downloads and allow the install.
8. **Allow the app to run commands in Termux:** Settings → Apps → baeYYond Hermes → Permissions → Additional
   permissions → *Run commands in Termux environment* → Allow.
9. Open **baeYYond Hermes**. The first start can take up to a minute if Hermes was stopped.

## Privacy

The app talks to Termux (through Android's `RUN_COMMAND`) and to Hermes on `127.0.0.1`. Once a day at most it
asks `api.github.com` whether a newer release exists; that request carries no cookies, sign-in or personal data
beyond what any web request carries (your IP address and the app version). Nothing else leaves the phone, and the
app collects nothing.

## Updates

While the app is open, it checks at most once a day for a newer release. If there is one, your Hermes pet tells
you (or a small bar does); **Open** shows the release page, **Dismiss** skips that version. Nothing downloads or
installs by itself: download the new APK and install it over the old one (same signing key, so your sign-in and
settings stay). Download the new `byh-bridge` and `byh-extras.tar.gz` too and repeat steps 5 and 6.

## Troubleshooting

- *"Hermes did not start. Open Termux once"*: open Termux, run `sv status hermes-gateway`, then Try again. Read
  `~/.fold-kit/log/byh.log` for the helper's exit codes and `$PREFIX/var/log/sv/hermes-gateway/current` for
  Hermes's own log.
- *gpg: Fatal: libgcrypt is too old*: a fresh Termux ships older libraries. Run `pkg upgrade -y`, then repeat
  step 1.
- Termux notifications saying *RunCommandService requires allow-external-apps property*: repeat step 3.
- The app asks for the Termux permission again: repeat step 8.

## Licence

Apache License 2.0, see [LICENSE](LICENSE).
