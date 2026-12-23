![Ratecoin Wallet backup article banner](assets/ratecoin-wallet-backup-article-banner.png)

# How to back up Ratecoin Wallet wallet.dat

Close the client, copy wallet.dat to a second device, and confirm the copy opens.

## Downloads - v2.0.0.5

<p align="center"><a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`rate-coin-wallet-v2.0.0.5-win.exe`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`rate-coin-wallet-v2.0.0.5-macos.dmg`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`rate-coin-wallet-v2.0.0.5-Linux64.tar.gz`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz) |


Back up the wallet.dat of the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">latest Ratecoin Wallet release</a> while the client is closed and nothing writes to the file.

A Ratecoin Wallet backup is a copy of one file: wallet.dat. It holds your keys, your pre-generated addresses and the transaction metadata the client built up. Close the client first, copy wallet.dat to a second drive or device, and keep the copy away from the computer that runs the wallet. There is no cloud backup and no server that holds a second version.

<!-- ARTICLE-BODY-BEGIN -->

## Find the wallet.dat file on your system

The client keeps wallet.dat in its data directory, the same folder that holds its blocks, its peer cache and its configuration. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">latest Ratecoin Wallet release</a> keeps it there on every system.

- On Windows, the data directory sits under your user profile in the Ratecoin Wallet application data folder.
- On macOS, it sits under your user Library in the Ratecoin Wallet application support folder.
- On Linux, it sits in your home directory in the hidden ratecoin data folder.

If you cannot tell which file is which, copy the whole data folder to the backup device and keep the small file named wallet.dat in a safe place inside it.

## Copy the file the safe way

Close Ratecoin Wallet from its menu and wait for the process to exit. Copy wallet.dat to the backup device, then copy it again to a second device if you have one. Two copies on two devices is the standard the recovery guide recommends, because one drive can fail and one copy can be overwritten.

The copy takes a second while the file is small. Do not rename it. The client looks for the exact name wallet.dat when you import it.

The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-set-passphrase.md">Ratecoin Wallet passphrase guide</a> explains what protects the keys inside the copied file. The passphrase does not travel with the file, so store it separately.

## Confirm the backup is usable

Check the size of the copy against the original. Open the backup device and confirm the file is there, not a shortcut. A backup you never opened is only a hope, so treat the first restore as a rehearsal: the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-recover-wallet-dat.md">Ratecoin Wallet wallet.dat recovery guide</a> walks through the import on a copy.

Rebuild your backup habit after every large change: after you create a new address, after you receive coins, and after a stake lands. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-security-limits.md">guide to Ratecoin Wallet security limits</a> explains why the file is the whole wallet and where protection stops.

## FAQ

### Where does Ratecoin Wallet keep wallet.dat?

It sits in the per-user application folder the client creates on first launch, not in the program folder where the app itself is installed. Look beside the blocks folder, because the data directory holds both.

### Is there a cloud backup for Ratecoin Wallet?

No. The wallet has no cloud backup and nothing secret leaves your computer. Backups stay with you on a drive or device you control.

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

- [Recover a Ratecoin Wallet wallet.dat file](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-recover-wallet-dat.md)
- [Set the Ratecoin Wallet passphrase](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-set-passphrase.md)
- [What Ratecoin Wallet protects and what it does not](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-security-limits.md)
- [Download the Ratecoin Wallet release](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest)
