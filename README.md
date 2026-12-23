![Ratecoin Wallet guides and how-tos](assets/ratecoin-wallet-xra-guides-hub-banner.png)

# Ratecoin Wallet guides: download, install, backup and recovery

Step-by-step guides for the official Ratecoin (XRA) desktop wallet on Windows, macOS and Linux.

<p align="center"><a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/blob/HEAD/COPYING"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.0.0.5

<p align="center"><a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`rate-coin-wallet-v2.0.0.5-win.exe`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`rate-coin-wallet-v2.0.0.5-macos.dmg`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`rate-coin-wallet-v2.0.0.5-Linux64.tar.gz`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz) |


> These guides cover the official Ratecoin Wallet from the RateCoin-XRA-network account. Never send a wallet file, passphrase or private key to anyone.

## What this guide set covers

This hub collects the Ratecoin Wallet guides for everything a holder does before staking starts: downloading the official build, installing it on each system, keeping it current, checking a file's SHA-256 value, setting a passphrase, backing up wallet.dat and recovering an old 2015 wallet file. It also covers sending and receiving XRA, understanding what the wallet protects, and checking a transaction in the companion explorer.

Every guide is written for the official Ratecoin Wallet v2.0.0.5 release, a standalone Proof-of-Stake desktop wallet for the Ratecoin (XRA) chain launched in June 2015. The client keeps keys in a Berkeley DB wallet.dat file with no seed phrase, signs sends and stakes locally, and runs on Windows, macOS and Linux as one client on the same chain. The guides name the exact release file and the commands you run, so you never have to guess which download is official.

Start each guide from the top. Every article answers its question in the first sentences, then gives the steps in order, then names the next action. Where a guide mentions a command, the install section below carries the same command in a copyable block for your system. Where a guide mentions a file, the download table above lists it with its published SHA-256 value. Read the article that matches your symptom and skip the rest; nothing in these guides asks you to change two settings at once.

## Guides by task

**Download and install.** Start with the [Ratecoin Wallet download guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-download-official.md) for the three release files, then follow the [install guide for Windows](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-install-windows.md), the [install guide for macOS](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-install-macos.md) or the [install guide for Linux](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-install-linux.md).

**Keep it current and verified.** Check a file before you run it with the [official download check](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-verify-download.md) and move to a new build with the [update guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-update-guide.md).

**Keys, passphrase and backups.** Set the encryption with the [passphrase guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-set-passphrase.md), copy your file with the [backup guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-backup-wallet-dat.md) and bring an old file forward with the [wallet.dat recovery guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-recover-wallet-dat.md).

**Coins in and out.** Send coins with the [send guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-send-xra.md) and receive them with the [receive guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-receive-xra.md).

**Security and chain checks.** Read what the software covers in the [security limits guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-security-limits.md) and confirm any payment in the [explorer guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-explorer-guide.md).

## Common problems and quick fixes

| Symptom | First fix |
|---|---|
| The file name looks close but not exact | Delete it and compare with the [official download guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-download-official.md) |
| The client opens but the height does not move | Install the current release and name the state with the [five sync states guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-not-syncing.md) |
| The passphrase prompt comes back | Confirm the file with the [passphrase guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-set-passphrase.md) |
| Import shows an empty balance | Let the rescan finish, then use the [recovery guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-recover-wallet-dat.md) |

If the browser address or the file name differs from the release, stop and start again from the download guide. A lookalike page copies the table and swaps the file, so the account address and the SHA-256 value are the two checks that catch it. When a check fails, delete the file and take a fresh one from the release page before you run anything.

The first fix for any problem is the current v2.0.0.5 release from the release page. Old builds from before the July 2015 fork cannot sync with the network.

## Questions people ask

### Which file do I need for my system?

Windows takes rate-coin-wallet-v2.0.0.5-win.exe, macOS takes rate-coin-wallet-v2.0.0.5-macos.dmg, and Linux takes rate-coin-wallet-v2.0.0.5-Linux64.tar.gz. Each file is one download and one install.

### Does Ratecoin Wallet use a seed phrase?

No. The key store lives in wallet.dat and is protected by your passphrase. Copy the file to a second device and keep the phrase apart from it.

### Can I recover a wallet.dat from a 2015 client?

Yes, with copies made first and the current client installed. The recovery guide covers the import, the rescan and the pre-fork case in order.

### Do I need the old client installed to read an old wallet file?

No. Ratecoin Wallet v2.0.0.5 reads wallet.dat directly. Leaving the 2015 client closed is the safer route.

### How do I check the SHA-256 value?

Run Get-FileHash on Windows, shasum -a 256 on macOS or sha256sum on Linux and compare the 64-character result with the checksum table. Every character must match before the file runs.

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


## About and license

These guides are published by RateCoin Community for the Ratecoin (XRA) network. Run the client on a computer you own and physically control, verify the SHA-256 value of every download, and never share your passphrase or wallet file. The wallet source is published under the MIT License; read the COPYING file in the main repository for the full text and copyright notices.
