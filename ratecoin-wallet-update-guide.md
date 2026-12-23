![Ratecoin Wallet update article banner](assets/ratecoin-wallet-update-article-banner.png)

# How to update Ratecoin Wallet to the current release

Back up wallet.dat, install v2.0.0.5 over the old build, and reopen the client.

## Downloads - v2.0.0.5

<p align="center"><a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`rate-coin-wallet-v2.0.0.5-win.exe`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`rate-coin-wallet-v2.0.0.5-macos.dmg`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`rate-coin-wallet-v2.0.0.5-Linux64.tar.gz`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz) |


Move to the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">latest Ratecoin Wallet release</a> with your existing wallet.dat untouched.

Updating Ratecoin Wallet means installing v2.0.0.5 the same way you installed the previous build, after copying wallet.dat somewhere safe. The new client reads the existing wallet.dat and the same chain, so keys, balance and staking history stay with you. Close the old client first, back up the file, run the new installer, then open the client and let it finish syncing.

<!-- ARTICLE-BODY-BEGIN -->

## Back up before you touch the old client

Close Ratecoin Wallet from its menu and wait for the process to exit. Open the client data directory and copy wallet.dat to a second drive or device. The copy is your fallback and your backup in one file.

The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-backup-wallet-dat.md">Ratecoin Wallet wallet.dat backup guide</a> shows where the file lives on each system and how to confirm the copy is complete. Do this before you download the new installer, not after.

## Install the new release over the old version

Download the v2.0.0.5 installer for your system from the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">latest Ratecoin Wallet release</a> page. On Windows run the new .exe installer. On macOS open the new .dmg and replace the app in Applications. On Linux extract the new archive into a fresh folder and point your launcher at it.

You do not need to uninstall the old build first. The installer replaces the program files and leaves the client data directory alone. When the install finishes, open Ratecoin Wallet and confirm the version in the client is v2.0.0.5.

If you prefer to start from the release page itself, the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-download-official.md">Ratecoin Wallet download guide</a> lists all three assets in one place.

## Check the new file before you run it

Every release ships three assets with a published SHA-256 value. Before you run the new installer, compare the value on the release page with the value your system computes for the downloaded file. A matching value means the file is the one published for v2.0.0.5.

The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-verify-download.md">official Ratecoin Wallet download check</a> gives the hash commands for Windows, macOS and Linux and explains what a mismatch means. Delete a file that does not match and download it again from the release page.

## Reopen the wallet after the update

Start the client and wait for it to reach the chain tip. An updated client still has to catch up on any blocks found while it was closed. Once synced, unlock the wallet and confirm your outputs show the expected age and staking status.

If you moved from a 2015 client rather than from an earlier v2 build, the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-migration-2015-client.md">move from the 2015 Ratecoin client guide</a> covers the extra wallet.dat step.

## FAQ

### Do I need to reinstall Ratecoin Wallet to update it?

No separate uninstall step is needed, because the new installer replaces the application files in place. Many people call that a reinstall, and it never removes your wallet.dat.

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

- [Back up Ratecoin Wallet wallet.dat](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-backup-wallet-dat.md)
- [Verify a Ratecoin Wallet download](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-verify-download.md)
- [Move from the 2015 Ratecoin client](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-migration-2015-client.md)
- [Download the Ratecoin Wallet release](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest)
