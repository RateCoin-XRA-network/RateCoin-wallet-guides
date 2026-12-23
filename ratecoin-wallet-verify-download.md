![Ratecoin Wallet download verification article banner](assets/ratecoin-wallet-official-download-article-banner.png)

# How to verify a Ratecoin Wallet download is official

Type the account address, match the asset name, and compare the SHA-256 value.

## Downloads - v2.0.0.5

<p align="center"><a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`rate-coin-wallet-v2.0.0.5-win.exe`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`rate-coin-wallet-v2.0.0.5-macos.dmg`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`rate-coin-wallet-v2.0.0.5-Linux64.tar.gz`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz) |


Use the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">official Ratecoin Wallet release</a> as your reference when you check any file.

An official Ratecoin Wallet download comes from the RateCoin-XRA-network account on GitHub and carries a published SHA-256 value. Check three things: the file came from that account, its name matches the v2.0.0.5 asset list, and the hash on your machine matches the hash in the table above. A file that fails any check is not the build you want to run.

<!-- ARTICLE-BODY-BEGIN -->

## Start from the account, not from a link

Type the GitHub account address yourself instead of clicking a link in a message, an advert or a video. Lookalike pages copy the download table and swap the file, so the address bar is the check that matters. The repository is RateCoin-XRA-network/RateCoin-wallet and the release tag is v2.0.0.5.

The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">current Ratecoin Wallet release</a> sits under that same account, so the address in the browser and the asset list on the page must agree.

An "updated wallet" from an unfamiliar page is the most common way coins are lost. Treat any build that did not come from that account as untrusted and keep it away from your wallet file.

## Match the file name to the asset list

The release has exactly three assets: rate-coin-wallet-v2.0.0.5-win.exe for Windows, rate-coin-wallet-v2.0.0.5-macos.dmg for macOS and rate-coin-wallet-v2.0.0.5-Linux64.tar.gz for Linux. Compare the file name in your Downloads folder character by character with the name in the table at the top of this page.

A different version number, a doubled extension or an extra word in the name means the file is not from this release. The full asset list is repeated in the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-download-official.md">Ratecoin Wallet download guide</a>.

Checking the file also tells you whether it should sit anywhere near your keys, which the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-security-limits.md">Ratecoin Wallet security limits guide</a> explains in plain terms.

## Check the SHA-256 value on your machine

Each operating system has a built-in way to hash a file. The table at the top of this page gives the expected value for each asset. Run the command below in a terminal on the file you downloaded.

- Windows PowerShell: Get-FileHash .\rate-coin-wallet-v2.0.0.5-win.exe -Algorithm SHA256
- macOS or Linux: shasum -a 256 rate-coin-wallet-v2.0.0.5-Linux64.tar.gz
- macOS: shasum -a 256 rate-coin-wallet-v2.0.0.5-macos.dmg

Compare the 64-character value your system prints with the value in the File and SHA-256 table above. Case does not matter, but every character must match. If the value differs, delete the file and download it again from the release page. Do not run a file that does not match.

Run the same check again after each <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-update-guide.md">Ratecoin Wallet update</a> so every new file gets the same scrutiny before it runs.

## FAQ

### What is a lookalike Ratecoin Wallet download?

A lookalike download is a file swapped in by a site that copies the official page. Its name may look close to the real asset, so the account address and the SHA-256 value are the checks that catch it.

### Is Ratecoin Wallet open source?

Yes. The Ratecoin Wallet source code sits in the public RateCoin-XRA-network/RateCoin-wallet repository under the MIT license, and the COPYING file at the repository root holds the license text.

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
- [What Ratecoin Wallet protects and what it does not](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-security-limits.md)
- [Update Ratecoin Wallet to the current release](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-update-guide.md)
- [Download the Ratecoin Wallet release](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest)
