# Keyring

A local, encrypted home for your API keys, for Mac and Android. No account, no cloud, no tracking: your keys stay on your own devices.

Made by Joshua Paul.

## Download

Get the newest version from **[Releases](../../releases/latest)**:

| Device | File | Needs |
| --- | --- | --- |
| Mac | `Keyring-3.1.0-arm64.dmg` | A Mac with Apple silicon (M1 or newer) |
| Android | `keyring-android-2.0.0.apk` | Android 9 or newer, 64-bit ARM (almost every phone from the last several years) |

## What it does

- **Keeps keys encrypted.** Everything is sealed with AES-256-GCM, unlocked by a master password that never leaves your device. Touch ID on the Mac, fingerprint on the phone.
- **Recognises keys** you paste, from OpenAI, GitHub, Stripe and many more, by reading the key itself.
- **Counts usage on the Mac.** Point your code at a key's tracked address and Keyring adds the real key, counts calls and tokens, and can cap calls per day. Web pages are refused unless you allow their site.
- **Locks itself** when you step away, when the Mac sleeps, or from any app with Control-Option-Command-L. Copied keys clear from the clipboard after a minute.
- **Syncs the Mac and phone** over your own Wi-Fi, after pairing once with a one-time code. Every message is encrypted.
- **Find APIs.** A directory of services, where to get a key for each, and whether they're up right now.
- **Checks a project folder** for keys written into files that git would publish.

## Install on a Mac

1. Open the `.dmg` and drag **Keyring** into Applications.
2. The first time, right-click Keyring and choose **Open**, then **Open** again. macOS asks because the app isn't from the App Store. If it still refuses, open System Settings → Privacy & Security and click **Open Anyway**.
3. Choose a master password of at least 12 characters. There is no reset, so don't lose it.

## Install on Android

1. Download the `.apk` on your phone and open it.
2. Allow your browser or Files app to install unknown apps when asked.
3. Choose a master password, and turn on fingerprint unlock in Settings if you like.

## Sync the two

1. On the Mac: Settings → **Sync with your phone** → turn it on → **Show a pairing code**.
2. On the phone: Settings → **Sync with a Mac**, then type the Mac's address and the code.

Both need to be on the same Wi-Fi. After that they sync on their own.

## Good to know

- **Back up.** Settings → **Save a backup** gives you an encrypted file that opens with your master password on either app.
- **It's a personal project.** It uses standard, strong encryption, but no outside security firm has reviewed it.
- **Keyring can't cancel a key at the service.** If a key may have leaked, replace it on the service's own site.

The source code is private. Questions or problems: open an issue here.
