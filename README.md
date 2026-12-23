> **Personal fork of [schlagmichdoch/PairDrop](https://github.com/schlagmichdoch/PairDrop), not the official project.** For the real thing, use upstream and [pairdrop.net](https://pairdrop.net).

## Why this fork exists

I run PairDrop on a home server to share files between friends from our phones over mobile data, with no open ports and no browser changes on their end. Upstream could not do that and some problems stayed open for months, so the `local` branch (the default here) carries a few patches:

* **Relay for every client.** `WS_FALLBACK=true` only enables the server relay, and upstream clients use it only when WebRTC is unsupported. This fork forces it for all clients, so transfers work where WebRTC cannot connect, such as mobile data. Upstream: issue #228 and branch `implement-ws-peers-as-fallback`.
* **Keepalive during relay transfers.** The server only reset its heartbeat on `pong`, which dropped large transfers part way. Any received message now resets it.
* **Security fixes.** Several server and client fixes found while reviewing the code, including one that could expose private pairing room secrets to unauthenticated clients.
* **Trusted client IP header.** Upstream trusts `cf-connecting-ip` and `x-forwarded-for` from any client, so a client could fake its IP to join another network's discovery room (upstream issue #510). `CLIENT_IP_HEADER` limits trust to one header set by your proxy.
* **Reconnect fixes.** The app reconnects after a suspension (upstream issue #498), and network change events no longer drop a healthy connection mid-transfer (upstream issue #515).
* **ua-parser-js 2.x import.** Upstream v1.11.5 fails to start on a fresh install because of it.

## Running this fork

### Settings

* **`WS_FALLBACK=true` is required.** Every transfer goes through your server's relay (nothing is stored), so plan for the bandwidth.
* **`CLIENT_IP_HEADER` is optional but recommended behind a reverse proxy.** Set it to a header your proxy overwrites on every request (for example `x-real-ip`) and PairDrop ignores `cf-connecting-ip` and `x-forwarded-for`. Unset, upstream behavior is unchanged.
* With nginx behind Cloudflare, trust `CF-Connecting-IP` only from Cloudflare's published ranges (`set_real_ip_from` plus `real_ip_header CF-Connecting-IP`) and pass `$remote_addr` as `X-Real-IP`.

### Install

Needs Node.js 15 or newer (I run 22). On a fresh Debian or Ubuntu machine:

```
git clone -b local https://github.com/bferd/PairDrop.git /opt/pairdrop
cd /opt/pairdrop && npm install
```

To try it, run `WS_FALLBACK=true CLIENT_IP_HEADER=x-real-ip npm start` (it listens on port 3000). To keep it running, create `/etc/systemd/system/pairdrop.service`, adjusting the path to `node` (`which node`):

```
[Unit]
Description=PairDrop
After=network.target

[Service]
WorkingDirectory=/opt/pairdrop
Environment=WS_FALLBACK=true
Environment=CLIENT_IP_HEADER=x-real-ip
ExecStart=/usr/bin/node server/index.js
Restart=always

[Install]
WantedBy=multi-user.target
```

Then run `systemctl daemon-reload && systemctl enable --now pairdrop` and put your reverse proxy in front of port 3000.

### Update

Each new upstream release is merged into `local` automatically. To update an install:

```
cd /opt/pairdrop && git pull && npm install && systemctl restart pairdrop
```

Then retest a transfer from a phone over mobile data.

## How it stays current

A scheduled GitHub Actions workflow (`.github/workflows/upstream-sync.yml`) merges each new upstream release tag into `local`, opens an issue with the update command, and emails it to me. Upstream workflow files are never merged. If a merge conflicts with a patch, it opens an issue instead.

No support is offered for this fork. If you want any of these changes upstream, they are free to take.

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-support%20this%20project-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/schrothdotca)

---

<div align="center">
  <a href="https://github.com/schlagmichdoch/PairDrop">
    <img src="public/images/android-chrome-512x512.png" alt="Logo"  width="150" height="150">
  </a>
 
  # _Send it_, with [PairDrop](https://pairdrop.net)

  <p>
    Local file sharing <a href="https://pairdrop.net"><strong>in your web browser</strong></a>. 
    <br>
    Inspired by Apple's AirDrop.
    <br> 
    Fork of Snapdrop.
    <br>
    <br>
    <a href="https://github.com/schlagmichdoch/PairDrop/issues">Report a bug</a>
    <br />
    <a href="https://github.com/schlagmichdoch/PairDrop/issues">Request feature</a>
  </p>
</div>
<br>

## Features
File sharing on your local network that works on all platforms.

- A multi-platform AirDrop-like solution that works.
  - Send images, documents or text via peer-to-peer connection to devices on the same local network.
- Internet transfers
  - Join temporary public rooms to transfer files easily over the Internet.
- Web-app 
  - Works on all devices with a modern web-browser.
 
Send a file from your phone to your laptop?
<br>Share photos in original quality with friends using Android and iOS?
<br>Share private files peer-to-peer between Linux systems?

<img src="docs/pairdrop_screenshot_mobile.gif" alt="Screenshot GIF showing PairDrop in use" style="width: 300px">

## Differences to the [Snapdrop](https://github.com/RobinLinus/snapdrop) it is based on
<details><summary>View all differences</summary>

### Paired Devices and Public Rooms — Internet Transfer
* Transfer files over the Internet between paired devices or by entering temporary public rooms.
* Connect to devices in complex network environments (public Wi-Fi, company network, iCloud Private Relay, VPN, etc.).
* Connect to devices on your mobile hotspot.
* Devices outside of your local network that are behind a NAT are auto-connected via the PairDrop TURN server.
* Devices from the local network, in the same public room, or previously paired are shown.

#### Persistent Device Pairing

Always connect to known devices

* Pair devices via a 6-digit code or a QR-Code.
* Paired devices always find each other via shared secrets independently of their local network. 
* Pairing is persistent. You find your devices even after reopening PairDrop.
* You can edit and unpair devices easily.

#### Temporary Public Rooms

Connect to others in complex network situations, or over the Internet.

* Enter a public room via a 5-letter code or a QR-code.
* Enter a public room to temporarily connect to devices outside your local network.
* All devices in the same public room see each other.
* Public rooms are temporary. Closing PairDrop  leaves all rooms.

### [Improved UI for Sending/Receiving Files](https://github.com/RobinLinus/snapdrop/issues/560)
* Files are transferred after a request is accepted. Files are auto-downloaded upon completing a transfer, if possible.
* Multiple files are downloaded as a ZIP file
* Download, share or save to gallery via the "Share" menu on Android and iOS.
* Multiple files are transferred at once with an overall progress indicator.

### Send Files or Text Directly From Share Menu, Context Menu or CLI
* [Send files directly from context menu on Ubuntu (using Nautilus)](docs/how-to.md#send-multiple-files-and-directories-directly-from-context-menu-on-ubuntu-using-nautilus)
* [Send files directly from the context menu on Windows](docs/how-to.md#send-files-directly-from-context-menu-on-windows)
* [Send directly from the "Share" menu on iOS](docs/how-to.md#send-directly-from-share-menu-on-ios)
* [Send directly from the "Share" menu on Android](docs/how-to.md#send-directly-from-share-menu-on-android)
* [Send directly via the command-line interface](docs/how-to.md#send-directly-via-command-line-interface)

### Other Changes
* Change your display name to easily differentiate your devices.
* [Paste files/text and choose the recipient afterwards ](https://github.com/RobinLinus/snapdrop/pull/534)
* [Prevent devices from sleeping on file transfer](https://github.com/RobinLinus/snapdrop/pull/413)
* Warn user before PairDrop is closed on file transfer
* Open PairDrop on multiple tabs simultaneously (Thanks [@willstott101](https://github.com/willstott101))
* [Video and audio preview](https://github.com/RobinLinus/snapdrop/pull/455) (Thanks [@victorwads](https://github.com/victorwads))
* Switch theme back to auto/system after dark or light mode is on
* Node-only implementation (Thanks [@Bellisario](https://github.com/Bellisario))
* Auto-restart on error (Thanks [@KaKi87](https://github.com/KaKi87))
* Lots of stability fixes (Thanks [@MWY001](https://github.com/MWY001) [@skiby7](https://github.com/skiby7) and [@willstott101](https://github.com/willstott101))
* To host PairDrop on your local network (e.g. on Raspberry Pi): [All peers connected with private IPs are discoverable by each other](https://github.com/RobinLinus/snapdrop/pull/558)
* When hosting PairDrop yourself, you can [set your own STUN/TURN servers](docs/host-your-own.md#specify-stunturn-servers)
* Translations.

</details>

## Translate PairDrop on [Hosted Weblate](https://hosted.weblate.org/engage/pairdrop/)
<a href="https://hosted.weblate.org/engage/pairdrop/">
<img src="https://hosted.weblate.org/widget/pairdrop/horizontal-blue.svg" alt="Translation status" style="width: 300px" />
</a>

## Built with the following awesome technologies:
* Vanilla HTML5 / JS ES6 / CSS 3 frontend
* [WebRTC](http://webrtc.org/) / WebSockets
* [Node.js](https://nodejs.org/en/) backend
* [Progressive web app (PWA)](https://en.wikipedia.org/wiki/Progressive_web_app) unified functionality
* [IndexedDB API](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API) storage handling
* [zip.js](https://gildas-lormeau.github.io/zip.js/) library
* [cyrb53](https://github.com/bryc/code/blob/master/jshash/experimental/cyrb53.js) super-fast hash function
* [NoSleep](https://github.com/richtr/NoSleep.js) display sleep, add wake lock ([MIT](licenses/MIT-NoSleep))
* [heic2any](https://github.com/alexcorvi/heic2any) HEIC/HEIF to PNG/GIF/JPEG ([MIT](licenses/MIT-heic2any))
* [Weblate](https://weblate.org/) web-based localization tool
* [BrowserStack](https://www.browserstack.com/) This project is tested with BrowserStack

[FAQ](docs/faq.md)

[Host your own instance with Docker or Node.js](docs/host-your-own.md).

## Support
<a href="https://www.buymeacoffee.com/pairdrop" target="_blank">
<img src="https://cdn.buymeacoffee.com/buttons/v2/default-blue.png" alt="Buy me a coffee" style="height: 60px !important;width: 217px !important;" >
</a>
<br />
<br />

PairDrop is libre, and always will be. \
If you find it useful and want to support free and open-source software, please consider donating using the button above. \
I footed the bill for the domain and the server, and you can help create and maintain great software by supporting me. \
Thank you very much for your contribution!

## Contributing
Feel free to [open an issue](https://github.com/schlagmichdoch/pairdrop/issues/new/choose) or a
[pull request](https://github.com/schlagmichdoch/pairdrop/pulls), following the
[Contributing Guidelines](CONTRIBUTING.md).
