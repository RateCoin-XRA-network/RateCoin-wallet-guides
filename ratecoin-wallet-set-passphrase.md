![Ratecoin Wallet passphrase article banner](assets/ratecoin-wallet-passphrase-article-banner.png)

# How to set and change the Ratecoin Wallet passphrase

Choose a passphrase on first start, and change it later from the unlocked wallet.

## Downloads - v2.0.0.5

<p align="center"><a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`rate-coin-wallet-v2.0.0.5-win.exe`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`rate-coin-wallet-v2.0.0.5-macos.dmg`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`rate-coin-wallet-v2.0.0.5-Linux64.tar.gz`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz) |


Set the passphrase inside the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">current Ratecoin Wallet release</a> on first start; it protects every key in wallet.dat.

Ratecoin Wallet encrypts the key store with a passphrase you choose on first start. The passphrase protects the keys inside wallet.dat and has no reset and no hint, so pick one you will remember. To change it later, open the unlocked wallet and use the passphrase change action. Without the passphrase the keys cannot be read by you or by anyone else.

<!-- ARTICLE-BODY-BEGIN -->

## Set the passphrase on first start

The first launch of Ratecoin Wallet asks for a passphrase before the key store exists. Type a phrase you will remember, confirm it, and store a written copy away from the computer. This is the only step that creates the encryption for wallet.dat.

The wallet does not use a seed phrase. There is no list of twelve words to write down and no recovery question. The passphrase and the wallet.dat file are the only two things that open the coins, which is why the file must be backed up and the phrase must be kept apart from it.

The client you set it in is the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">latest Ratecoin Wallet release</a>, and every v2.0.0.5 install uses the same key store format on Windows, macOS and Linux.

## Change the passphrase later

Open the wallet, unlock it with the current passphrase, and run the passphrase change action. The client re-encrypts the key store with the new phrase in one step. Close any other wallet window first so nothing else writes to the file.

After the change finishes, the old passphrase no longer opens the wallet. Write the new one down before you close the client. If you forget it after the change, the coins in that file cannot be opened again by any tool or support service.

## What the passphrase does and does not protect

The passphrase encrypts the keys inside wallet.dat. It does not encrypt the file itself, and it is not a password to any online account, because Ratecoin Wallet has no account. Anyone who holds both the file and the passphrase holds the coins.

Keep a passphrase-protected copy of the file on a second device. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-backup-wallet-dat.md">Ratecoin Wallet wallet.dat backup guide</a> shows where the file lives and how to copy it while the client is closed.

Staking needs the wallet unlocked while it runs, so read the <a href="https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-unlock-for-staking.md">guide to unlocking Ratecoin Wallet for staking</a> before you leave a wallet unlocked for long periods.

## FAQ

### Does Ratecoin Wallet use a seed phrase?

No. Ratecoin Wallet keeps keys in a Berkeley DB wallet.dat file protected by your passphrase, and it has no seed phrase. The file and the passphrase are the backup.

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
- [What Ratecoin Wallet protects and what it does not](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-security-limits.md)
- [Unlock Ratecoin Wallet for staking](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-unlock-for-staking.md)
- [Download the Ratecoin Wallet release](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest)
