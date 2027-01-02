<img src="icon.png" width="96" alt="Veli">

# Veli for Android and Android TV

**English** · [Русский](README.ru.md) · [简体中文](README.zh.md) · [العربية](README.ar.md) · [فارسی](README.fa.md)

A free VPN app for phones, tablets and TVs with Android 8.0 or newer. Paste a link from your VPN service, scan a QR code, or connect to your own server. No sign-up, no email.

**[Download](https://velivpn.com/dl/android/)** · [Website](https://velivpn.com/download/android/) · [Docs](https://velivpn.com/docs/android/)

<p>
<img src="images/en/home.webp" width="32%" alt="Home, the VPN is on">
<img src="images/en/profiles.webp" width="32%" alt="Profiles">
<img src="images/en/apps-and-sites.webp" width="32%" alt="Apps and sites">
</p>

- [Which file to take](#which-file-to-take)
- [Install on a phone](#install-on-a-phone)
- [Install on a TV](#install-on-a-tv)
- [What connects](#what-connects)
- [What the app can do](#what-the-app-can-do)
- [Your own server](#your-own-server)
- [If it does not work](#if-it-does-not-work)

## Which file to take

| File | For what | |
|---|---|---|
| one file for all | any phone, tablet or TV. Take this one if you are not sure | [Download](https://velivpn.com/dl/android/) |
| arm64-v8a | almost every phone, a smaller file | [Download](https://velivpn.com/dl/android-arm64/) |
| armeabi-v7a | most TVs, set-top boxes and older phones, a smaller file | [Download](https://velivpn.com/dl/android-armv7/) |
| x86_64 | emulators and x86 devices | [Download](https://velivpn.com/dl/android-x86_64/) |

If you took the big one, don't worry: from then on the app updates itself with the file for your processor.

## Install on a phone

1. Download the APK and open it. The phone asks whether apps may be installed from this source, allow it.
2. Open Veli. While there are no servers, "Add" is right on Home. Paste a link, a key or a subscription address. You can also scan a QR code or open a file.
3. Tap the big button. The first time Android asks for VPN permission. The button turns green and the speed appears under it.
4. So that the system doesn't stop the VPN in the background: Settings → "Work in the background" → Veli → "Don't optimize".

Is the server already in Veli on your computer? Open the profile's menu there, choose "QR code for the phone" and scan it: Add → "Scan a QR code".

## Install on a TV

<p>
<img src="images/en/tv.webp" width="70%" alt="Veli on a TV">
</p>

1. Put the Downloader app on the TV and type `velivpn.com/dl/tv` in it. Or bring the APK on a USB stick. Allow the install when the TV asks.
2. Open Veli and choose "From a phone". A QR code appears on the screen.
3. Point your phone's camera at the code. The phone has to be on the same home network. Paste the link on the page that opens and send it: the server appears on the TV.
4. Press OK on the big button and allow the VPN.

The page is served by the TV itself and works only in your home network, while the code is on the screen. To have the VPN come back after the TV restarts, turn on Settings → "Connect on startup".

With the remote: arrows, OK and Back. Hold OK on a profile to open its menu.

Samsung and LG TVs don't run Android, so Veli can't be installed on them. Put it on the [router](https://github.com/velivpn/veli-routers) or plug in an Android TV box.

More: [Android TV](https://velivpn.com/docs/tv/)

## What connects

| | |
|---|---|
| Works on a phone | VLESS and Reality, VMess, Trojan, Shadowsocks, Hysteria2, WireGuard, AmneziaWG, Veli |
| Works only on a computer | OpenVPN, TUIC, ready-made sing-box configurations |
| Subscriptions | ordinary and Clash, the app takes the servers from the list |

If a link can't work on a phone, the app says so right away.

## What the app can do

- **Real server check.** A server can answer a ping while the VPN doesn't go through it. Veli checks the protocol itself and shows the time or the reason: "blocked", "no answer", "port closed".
- **Fastest.** Chooses among the servers that really pass traffic.
- **Apps and sites.** Which app goes through the VPN and which goes around it. Ready-made lists of sites, and your whole country directly.
- **Tiles and a widget.** Turn the VPN on, go to the next server or pause for 15 minutes without opening the app.
- **Pause and schedule.** The VPN comes back by itself after a pause, and turns on and off by days and hours. Both are in Settings.
- **Diagnostics.** Network, sites, privacy and speed in one button.
- **A copy from the computer.** Settings → "Backup" opens a file made by Veli on a computer: profiles, subscriptions and folders come over.
- **Updates.** A notice on Home says a new version is out. "Update" installs it over the old one, profiles and settings stay.

## Your own server

Veli can install a VPN on your server right from the phone: Add → "Your own server", then the address and the password from the host. What the server needs and what you can do with it later: [Your server](https://velivpn.com/docs/server/).

## If it does not work

| What you see | What to do |
|---|---|
| The VPN turns off by itself | Settings → "Work in the background" → Veli → "Don't optimize" |
| Connected, but no internet | Try another server. Check that Private DNS in Android's network settings is off or automatic |
| The server is "blocked" | The network doesn't let this protocol through. Take a server with another one |
| The phone doesn't open the page from the TV's code | The phone and the TV have to be on the same home network, not on a guest one and not on mobile data. The code works for five minutes, then press "Show a new code" |
| The request to allow a VPN doesn't open on the TV | The system of some TVs has no VPN part. VPN apps don't work on such a TV |
| The schedule is late | Turn off battery optimization for Veli |

More: [Android](https://velivpn.com/docs/android/), [If it does not work](https://velivpn.com/docs/troubleshoot/)

## Check the file

The SHA-256 sum of every file is at the bottom of the [download page](https://velivpn.com/download/). Download Veli only from [velivpn.com](https://velivpn.com/download/).

## Questions and bugs

Open an [issue in velivpn/veli](https://github.com/velivpn/veli/issues): it is one place for all the apps. Say your phone or TV model, the Android version and the version of Veli. Please don't post your links and keys.

The code is private for now. This repository is here for the download links and docs.

[Terms](https://velivpn.com/terms/) · [Privacy](https://velivpn.com/privacy/)
