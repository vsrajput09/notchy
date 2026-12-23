<div align="center">

<img src="docs/icon.png" width="140" alt="Notchy icon">

# Notchy

Music, focus and dictation, tucked into your Mac's notch.

### [⬇︎ Download Notchy](https://github.com/vsrajput09/notchy/raw/main/Notchy.dmg)

<sub>For Macs with Apple silicon (M1 or newer) on macOS 14 or later</sub>

<img src="docs/music.png" width="480" alt="The music screen"><br><br> <img src="docs/focus.png" width="480" alt="The focus and tools screen">

</div>

---

## What it does

Move your pointer to the notch and it opens. No notch? Use the top middle of the screen.

- **Music:** see and control what's playing in Spotify or Apple Music.
- **Focus timer:** focus and break sessions with a countdown beside the notch, a weekly chart, and a nudge (or a block) when you drift to a distracting site.
- **Dictation:** hold right ⌥, speak, let go. Your words appear wherever you're typing, in British or American spelling.
- **Voice commands:** "remind me at 5 to call Mum", "open Spotify", "take a note". The full list is in Settings › Dictation.
- **Handy tools:** clipboard history, a shelf for files, quick notes, Do Not Disturb and a shortcut to Claude.
- **Awake:** stops your Mac sleeping for as long as you choose. Closing the lid still sleeps it.

Only want the notch, or only dictation? Turn the other one off in Settings › General.

## Install

1. Download **Notchy** with the link above and open the `.dmg`.
2. Drag **Notchy** onto **Applications**.
3. Open **Notchy** from Applications.

**The first time,** macOS will say it can't check Notchy, because it isn't registered with Apple's paid developer programme:

1. Click **Done**.
2. Go to **System Settings › Privacy & Security** and scroll down.
3. Click **Open Anyway** beside Notchy, then confirm.

You only do that once. From then on Notchy keeps itself up to date: it checks once a day and installs new versions while you're away from your Mac (you can turn this off in Settings › General). Notchy has no Dock icon: look for the little creature in the menu bar. The speech model for dictation downloads the first time you open the app.

### Permissions

macOS asks when a feature needs one. You can say no, and everything else still works.

| Permission | What it's for |
|---|---|
| Accessibility | Dictation: noticing the key and pasting your words |
| Microphone | Dictation, only while you're using it |
| Automation | Controlling Spotify, Music and Notes; checking the browser tab for focus nudges |
| Reminders | Showing and adding reminders |

## Privacy

No account and no analytics. Your speech is turned into text on your Mac and recordings aren't saved. Clipboard, dictation and focus history stay on your Mac. Notchy goes online to check this page for updates, to download the speech model, to fetch Spotify cover art, and when you ask it to open or search for something. If the speech model isn't ready, dictation can use Apple's speech recognition instead, which may send audio to Apple.

## Remove

Turn off **Open Notchy when you log in** in Settings, quit Notchy from its menu bar icon, then move it from Applications to the Bin.

## Licence

Free to download and use. Notchy is closed source, © 2026 vsrajput09, all rights reserved: see [LICENSE](LICENSE).
Speech recognition by [NVIDIA Parakeet](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) (CC BY 4.0) with [FluidAudio](https://github.com/FluidInference/FluidAudio) (Apache 2.0): see [third-party notices](THIRD-PARTY-NOTICES.txt).
