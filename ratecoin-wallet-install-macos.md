![Ratecoin Wallet macOS install article banner](assets/ratecoin-wallet-macos-article-banner.png)

# How to install Ratecoin Wallet on macOS

Open the disk image, copy the app, and start the first sync.

## Downloads - v2.0.0.5

<p align="center"><a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`rate-coin-wallet-v2.0.0.5-win.exe`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`rate-coin-wallet-v2.0.0.5-macos.dmg`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`rate-coin-wallet-v2.0.0.5-Linux64.tar.gz`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz) |


Use the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">latest Ratecoin Wallet release</a> for macOS and the client is ready in a few clicks.

Ratecoin Wallet v2.0.0.5 for macOS ships as one disk image, rate-coin-wallet-v2.0.0.5-macos.dmg. Open it, drag the Ratecoin Wallet app into Applications, and launch it from there. The client needs macOS 12 or later. On first start it creates the encrypted key store, so set a passphrase you will remember and back up wallet.dat.

<!-- ARTICLE-BODY-BEGIN -->

## Check the disk image before you open it

The macOS asset is named rate-coin-wallet-v2.0.0.5-macos.dmg and it sits in the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">latest Ratecoin Wallet release</a> beside the Windows and Linux builds. Open the Downloads folder and confirm the name matches before you double-click. A file from a message, an advert or a video is not this download.

If you want the file checked against the published hash first, the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-verify-download.md">Ratecoin Wallet download verification steps</a> show how to compare the SHA-256 value and the file name.

## Move the app into Applications

Double-click the disk image to mount it. A window opens with the Ratecoin Wallet app inside. Drag the app onto the Applications folder in the same window, then eject the disk image.

Run Ratecoin Wallet from Applications, not from the mounted image. Running it from the image works once but loses the app when the image is ejected, and the next launch will not find it.

The first launch asks for a passphrase for the new key store. macOS may also ask you to confirm that the downloaded app should open. Allow it to run. The client then opens on the sync view and begins connecting to peers.

## Finish the first launch

1. Enter a passphrase and confirm it. There is no reset and no hint, so store it away from the machine.
2. Let the client connect and start downloading blocks. The height climbs as headers and blocks arrive.
3. Copy wallet.dat to a second drive or device before you hold coins in the wallet.

The wallet.dat file lives in the client data directory on this Mac. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-backup-wallet-dat.md">Ratecoin Wallet wallet.dat backup guide</a> names the file and shows how to copy it while the client is closed.

If the client opens but the height stays still, work through the five sync states before you change any setting. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-not-syncing.md">Ratecoin Wallet sync troubleshooting guide</a> starts with the easiest check.

## FAQ

### Which file is the macOS disk image?

The macOS disk image is rate-coin-wallet-v2.0.0.5-macos.dmg from the v2.0.0.5 release. It holds the Ratecoin Wallet app for macOS 12 or later.

<!-- ARTICLE-BODY-END -->

## How to install Ratecoin Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe">rate-coin-wallet-v2.0.0.5-win.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `98ffbaf5c60fbb0823ab3b1bf10d202eb0307c20ca76c9305783cf2280ddbe50`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg">rate-coin-wallet-v2.0.0.5-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `52946079a7155d513e57eb5caf2dc913cc2b8ee75e1bd4fd3e76591ebbf0e7be`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.tar.gz https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz && tar -xf app.tar.gz && chmod +x rate-coin-wallet && ./rate-coin-wallet
```

Manual install:
1. Download <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz">rate-coin-wallet-v2.0.0.5-Linux64.tar.gz</a>.
2. Extract the archive.
3. Run `rate-coin-wallet`.

Check the download: run the command below and compare the result with `2b8151e6b311665a83185e7e59edfad01cd3ef2fb2f6860bf461214bb800d08c`.

```bash
sha256sum app.tar.gz
```


## Related guides

- [Download Ratecoin Wallet for every system](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-download-official.md)
- [Back up Ratecoin Wallet wallet.dat](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-backup-wallet-dat.md)
- [Fix Ratecoin Wallet not syncing](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-not-syncing.md)
- [Download the Ratecoin Wallet release](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest)
