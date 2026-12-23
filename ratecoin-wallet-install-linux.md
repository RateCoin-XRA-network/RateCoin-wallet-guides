![Ratecoin Wallet Linux install article banner](assets/ratecoin-wallet-linux-article-banner.png)

# How to install Ratecoin Wallet on Linux

Unpack the 64-bit archive into your home folder and launch the client.

## Downloads - v2.0.0.5

<p align="center"><a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`rate-coin-wallet-v2.0.0.5-win.exe`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`rate-coin-wallet-v2.0.0.5-macos.dmg`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`rate-coin-wallet-v2.0.0.5-Linux64.tar.gz`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz) |


Start with the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">official Ratecoin Wallet release</a> and the Linux client runs from your own home folder.

Ratecoin Wallet v2.0.0.5 for Linux is one 64-bit archive, rate-coin-wallet-v2.0.0.5-Linux64.tar.gz. Extract it into a folder you own, open that folder in a terminal, and run the launch file inside. The client needs x64 Ubuntu 20.04 or later, or an equivalent distribution. On first start it creates the encrypted key store and starts syncing.

<!-- ARTICLE-BODY-BEGIN -->

## Get the archive and check the name

Download rate-coin-wallet-v2.0.0.5-Linux64.tar.gz from the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">official Ratecoin Wallet release</a> page. The 64-bit archive is the only Linux asset in v2.0.0.5. Confirm the full filename in your Downloads folder before you unpack anything.

The release also publishes a SHA-256 value for this archive. To compare it with your file, use the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-verify-download.md">Ratecoin Wallet download verification steps</a> before the first run.

## Unpack into a folder you own

Create a folder such as ratecoin-wallet in your home directory and extract the archive there. The commands for this step sit in the install section at the bottom of this page. Keep the whole extracted folder together, because the client and its libraries live side by side inside it.

Do not unpack into a system folder. A wallet you can read, back up and move should stay in your own home directory.

The archive has no system installer, so nothing is added to your application menu automatically. If you want a launcher entry, point it at the launch file inside the extracted folder.

## Run the launch file

Open a terminal in the extracted folder and run the launch file with the command shown in the install section below. The client window opens on the sync view. On first run it creates the data directory and the encrypted key store.

If the client reports a missing library, install the Qt runtime packages for your distribution and run the same launch file again. The client does not need root rights after the runtime packages are present.

Set a passphrase when the first-run prompt appears, then let the client sync. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-sync-config-file.md">Ratecoin Wallet configuration guide</a> explains the peer list in case the height stays at zero.

## FAQ

### Which file is the Linux build?

The Linux build is rate-coin-wallet-v2.0.0.5-Linux64.tar.gz, a 64-bit archive for x64 Ubuntu 20.04 or later and equivalent distributions.

### Where do I run a Ratecoin Wallet file without an installer?

Extract the archive into a folder in your home directory and run the launch file from that folder. There is no system install step and no application menu entry to wait for.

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
- [Fix the Ratecoin Wallet configuration file](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-sync-config-file.md)
- [Download the Ratecoin Wallet release](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest)
