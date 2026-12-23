# Notchy

<img src="docs/icon.png" width="120" alt="Notchy icon">

A small app that turns the notch on your Mac into something useful. Hover over the notch to open it. On a
Mac or monitor without a notch, move the pointer to the top middle of the screen.

### [⬇ Download Notchy for Mac](https://github.com/vsrajput09/notchy/raw/main/Notchy.dmg)

![Music](docs/music.png)
![Focus and tools](docs/focus.png)

## Install

Needs a Mac with Apple silicon (M1 or newer) and macOS 14 or later.

1. **[Download Notchy.dmg](https://github.com/vsrajput09/notchy/raw/main/Notchy.dmg)** (version 1.0, 5 MB).
2. Open it and drag **Notchy** onto **Applications**.
3. Open Notchy. macOS will say it can't check the app, because it isn't registered with Apple's paid
   developer programme. Click **Done**, then go to **System Settings › Privacy & Security**, scroll down and
   click **Open Anyway**. You only do this once.
4. Notchy has no Dock icon. Look for the little creature in the menu bar at the top of the screen.

macOS asks for permissions only when a feature needs them. You can say no to any of them.

| Permission | What it is for |
|---|---|
| Accessibility | Dictation: hearing the key and pasting your words |
| Microphone | Dictation, only while you hold the key |
| Automation | Controlling Spotify, Music and Notes; checking the browser tab for focus nudges |
| Reminders | Showing and adding reminders |

## What it does

- **Music**: Spotify or Apple Music, with cover, progress and controls.
- **Focus timer**: focus and break sessions, a weekly chart, and nudges when you open a distracting site.
  The countdown sits beside the notch.
- **Dictation**: hold right ⌥, speak, let go. Your words are typed wherever the cursor is, in British
  spelling (or American, in Settings). The speech model downloads the first time you open Notchy.
- **Voice commands**: "remind me at 5 to call Mum", "open Spotify", "take a note…". The full list is in
  Settings › Dictation.
- **Clipboard** history, a **Shelf** for files, **Quick Note**, **Do Not Disturb**, and **Claude** (⌃⌥C).
- **Awake**: stops the Mac sleeping for as long as you choose. Closing the lid still sleeps it.

Only want one half? **Settings › General** has separate switches for the notch and for dictation.

## Privacy

No account and no analytics. Speech is turned into text on your Mac; recordings are never saved. Clipboard
history, dictation history and focus times stay on your Mac. Notchy goes online only to download the speech
model, to fetch Spotify cover art, and when you ask it to open a website. If the speech model isn't ready,
dictation can use Apple's speech recognition instead, which may send audio to Apple.

## Remove

Turn off **Open Notchy when you log in** in Settings, quit Notchy from its menu, and move it to the Bin.

## Credits

Speech recognition: [Parakeet TDT 0.6B v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) by NVIDIA
(CC BY 4.0), run with [FluidAudio](https://github.com/FluidInference/FluidAudio) by FluidInference (Apache 2.0).

See [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

## Licence

Free to download and use. Notchy is closed source: © 2026 vsrajput09, all rights reserved. See [LICENSE](LICENSE).
