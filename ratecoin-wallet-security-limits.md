![Ratecoin Wallet security article banner](assets/ratecoin-wallet-security-article-banner.png)

# What Ratecoin Wallet protects and where protection stops

Keys stay on your device under a passphrase; everything else is your job.

## Downloads - v2.0.0.5

<p align="center"><a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`rate-coin-wallet-v2.0.0.5-win.exe`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`rate-coin-wallet-v2.0.0.5-macos.dmg`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`rate-coin-wallet-v2.0.0.5-Linux64.tar.gz`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz) |


Install the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">current Ratecoin Wallet release</a> and the encryption protects your keys on disk, not a machine that is already compromised.

Ratecoin Wallet is a non-custodial desktop wallet. It generates keys on your device, encrypts them inside wallet.dat with your passphrase, and signs sends and stakes locally. It protects your keys from anyone who does not have the file and the passphrase. It cannot protect a computer that malware controls while the wallet is unlocked, and it cannot protect you from a convincing person who asks for the file.

<!-- ARTICLE-BODY-BEGIN -->

## What the wallet protects

Keys are generated on your device, and there is no account, no registration and no identifier needed to create a wallet. The key store is encrypted with the passphrase you choose and decrypted only when the wallet must sign, for a send or for a stake while it is unlocked. The build that does this is the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">current Ratecoin Wallet release</a>, installed from the official account.

Nothing secret is transmitted. The wallet sends no private key, no passphrase and no recovery file anywhere, and there is no cloud backup of secret material to opt into. An encrypted file at rest and a locally signed transaction cover the two threats the software can address.

Use the official build only. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-verify-download.md">Ratecoin Wallet download verification guide</a> shows how the account address and the SHA-256 value confirm the file.

## Where the protection stops

A wallet cannot defend against the operating system it runs on. If malware controls your machine while the key store is unlocked, the keys are readable and the coins are gone, and no encryption in the file changes that. This is the boundary of every self-custody wallet.

Staking makes that boundary more relevant because staking needs the key store unlocked while the wallet runs. That is the trade: one unlocked process can sign a block, and the same process can sign anything else while it is open.

The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-set-passphrase.md">Ratecoin Wallet passphrase guide</a> explains why a forgotten passphrase has no reset and why the file and the phrase must be stored apart.

The <a href="https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-unlock-for-staking.md">guide to unlocking Ratecoin Wallet for staking</a> covers the safe place to leave a wallet unlocked.

## Lookalike downloads and people who ask

An "updated wallet" from an unfamiliar domain is the obvious way to lose coins. Type the GitHub account address yourself rather than clicking a link in a message, an advert or a video. Take a build from the release page only, and inspect the source in the public RateCoin-XRA-network account if you want to read it.

No legitimate wallet asks for your recovery phrase, your private key, your passphrase or a copy of your wallet.dat. No one asks for a screen share while you type a passphrase. Treat a message that does as an attack and close it.

## FAQ

### What does Ratecoin Wallet protect?

It protects the keys stored in wallet.dat with your passphrase and signs sends and stakes on your device without sending secret material anywhere.

### Where does Ratecoin Wallet protection stop?

Protection stops at the operating system. Malware on an unlocked machine or a convincing person who gets the file and the passphrase can take the coins.

### How are Ratecoin Wallet keys stored?

Keys live in a Berkeley DB wallet.dat file encrypted with your passphrase. There is no seed phrase and no online account behind them.

### Is it safe to stake on a shared computer?

No. A shared machine gives other people and other software the same access to an unlocked key store. Keep staking on a computer that only you use and control.

### Does anyone need my wallet file or passphrase?

No. No support process, no staking service and no wallet tool needs your file, your passphrase or your private key. Anyone who asks is the attack.

### How do I report a Ratecoin Wallet security flaw?

Report a serious flaw privately before it is described anywhere public. An exploit posted in a forum is a theft scheduled for everyone who has not read it yet.

### Do I need an account to use Ratecoin Wallet?

No. The wallet creates keys on your device with no account, no registration and no identifier, and it has no server that holds a copy of your keys.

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

- [Verify a Ratecoin Wallet download](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-verify-download.md)
- [Set the Ratecoin Wallet passphrase](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-set-passphrase.md)
- [Unlock Ratecoin Wallet for staking](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-unlock-for-staking.md)
- [Download the Ratecoin Wallet release](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest)
