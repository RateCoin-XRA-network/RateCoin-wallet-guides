![Ratecoin Wallet Windows install article banner](assets/ratecoin-wallet-windows-article-banner.png)

# How to install Ratecoin Wallet on Windows

Run the Windows installer, open the client, and let it start syncing.

## Downloads - v2.0.0.5

<p align="center"><a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`rate-coin-wallet-v2.0.0.5-win.exe`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`rate-coin-wallet-v2.0.0.5-macos.dmg`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`rate-coin-wallet-v2.0.0.5-Linux64.tar.gz`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz) |


Run the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">current Ratecoin Wallet release</a> for Windows and the client is on your desktop in about a minute.

Ratecoin Wallet v2.0.0.5 installs on Windows from one .exe file, rate-coin-wallet-v2.0.0.5-win.exe. Double-click it, accept the default folder, and open the client from the Start menu. On first start the client creates an encrypted key store and starts downloading blocks from its peers. Set a passphrase you will remember, then back up wallet.dat.

<!-- ARTICLE-BODY-BEGIN -->

## Before you double-click the Windows installer

Confirm that the file in your Downloads folder is rate-coin-wallet-v2.0.0.5-win.exe from the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">current Ratecoin Wallet release</a> and that nothing was added to the name. The Windows release is a single .exe installer for 64-bit Windows 10 (1909) or later. It does not need a separate runtime, and it does not ask you to create an account.

Close other wallets before you install, so the new client is the only program writing to its data folder. If you already hold an old wallet.dat from a 2015 client, keep that file where it is for now and finish the install first. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-download-official.md">Ratecoin Wallet download guide</a> names every file in the release if you need to check the exact asset.

## What happens inside the Windows installer

The installer copies the Qt client into a program folder and adds a Start menu entry. Accept the default location unless you keep programs on another drive. When the progress bar finishes, the installer closes and the client is ready to run.

The first launch creates the data directory where blocks, peers and wallet.dat live. Windows may show a security prompt for a new program; allow Ratecoin Wallet to run. The client opens on a sync view. Leave it open and let the height climb.

## Open the client and finish first-run setup

1. Start Ratecoin Wallet from the Start menu.
2. Choose a passphrase for the key store and confirm it. The passphrase encrypts the keys inside wallet.dat and has no reset, so write it down somewhere safe.
3. Wait for the sync to begin. The client shows connected peers and a rising block height.
4. Copy wallet.dat to a second device before you send or stake anything.

If the height does not move after a few minutes, the client is in one state or another that you can name. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-not-syncing.md">Ratecoin Wallet not syncing guide</a> walks through the five states and what each one needs.

## FAQ

### Which file is the Windows installer?

The Windows installer is rate-coin-wallet-v2.0.0.5-win.exe from the v2.0.0.5 release. The .dmg file beside it is for macOS and the .tar.gz file is for Linux.

### What happens after I install Ratecoin Wallet?

On first start the client creates an encrypted key store and begins downloading blocks from its peers. The balance and staking status are final once the height reaches the chain tip.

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
- [Set the Ratecoin Wallet passphrase](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-set-passphrase.md)
- [Fix Ratecoin Wallet not syncing](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-not-syncing.md)
- [Download the Ratecoin Wallet release](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest)
