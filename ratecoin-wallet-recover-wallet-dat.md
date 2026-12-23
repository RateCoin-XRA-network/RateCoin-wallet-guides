![Ratecoin Wallet wallet.dat recovery article banner](assets/ratecoin-wallet-dat-recovery-article-banner.png)

# How to recover a Ratecoin Wallet wallet.dat file

Copy the old file first, import the copy into v2.0.0.5, and rescan the chain.

## Downloads - v2.0.0.5

<p align="center"><a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`rate-coin-wallet-v2.0.0.5-win.exe`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`rate-coin-wallet-v2.0.0.5-macos.dmg`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`rate-coin-wallet-v2.0.0.5-Linux64.tar.gz`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz) |


Use the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">current Ratecoin Wallet release</a> to read an old wallet.dat, and work only from a copy.

A 2015 Ratecoin wallet keeps its keys in a Berkeley DB wallet.dat file with no seed phrase. To recover from it, copy the file to a safe place, import that copy into Ratecoin Wallet v2.0.0.5, and let the client rescan the chain. If the file has the right passphrase and predates no fork problem, the balance appears once the rescan reaches the chain tip.

<!-- ARTICLE-BODY-BEGIN -->

## Copy wallet.dat before you open anything

Two copies, on two devices if you have them, made before you launch any wallet. Use the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">current Ratecoin Wallet release</a> for the import once the copies are ready. The file is irreplaceable: no server holds a second version and no support line can restore it. Copy the whole data folder if you are unsure which file is the wallet; the wallet is the small one named wallet.dat.

Leave the old client closed from this point on. Running a 2015 client is the step most likely to cost you the file, and you do not need it installed to read the file. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-backup-wallet-dat.md">Ratecoin Wallet wallet.dat backup guide</a> shows the data directory on each system.

## Import the copy into Ratecoin Wallet

1. Start Ratecoin Wallet v2.0.0.5 and wait until the height reaches the chain tip.
2. Choose the import action and select the wallet.dat copy, not the original file.
3. Enter the passphrase that protected the file, if it had one.
4. Let the client rescan. The balance fills in as the rescan passes the blocks that paid you.

The import reads the keys from the copy and never writes to the old file. Keep both copies until you see the coins and have sent a small test amount.

## What to expect after the rescan

Coins still need 50 blocks before they can be spent, and four hours of age before they can stake. The client shows both clocks on each output. If the balance stays at zero after a full rescan, the cause is one of three: the file predates the 2015 fork, the coins were held by a pool, or the passphrase belongs to another file.

The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-zero-balance-after-import.md">guide to zero balance after wallet.dat import</a> above separates those three cases step by step before you try anything else.

## Leave the old client behind

Once the balance is visible, you do not need the 2015 client again. Nothing else in its data folder is worth keeping; blocks, peers and configuration rebuild from the network in a few hours, and the wallet cannot. Move forward with the current build from the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-migration-2015-client.md">move from the 2015 Ratecoin client guide</a>.

## FAQ

### Do I need the 2015 client installed to recover my wallet?

No. Ratecoin Wallet v2.0.0.5 reads the wallet.dat file directly, so the old client can stay uninstalled and closed. Working from a copy without launching the old client is the safer route.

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
- [Fix zero balance after wallet.dat import](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-zero-balance-after-import.md)
- [Move from the 2015 Ratecoin client](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-migration-2015-client.md)
- [Download the Ratecoin Wallet release](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest)
