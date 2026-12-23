![Ratecoin Wallet Ratecoin-explorer article banner](assets/ratecoin-wallet-explorer-article-banner.png)

# How to check XRA transactions in Ratecoin-explorer

Look up an address or a transaction in the companion explorer and compare it with the wallet.

## Downloads - v2.0.0.5

<p align="center"><a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`rate-coin-wallet-v2.0.0.5-win.exe`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`rate-coin-wallet-v2.0.0.5-macos.dmg`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`rate-coin-wallet-v2.0.0.5-Linux64.tar.gz`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz) |


Confirm any XRA payment against the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">latest Ratecoin Wallet release</a> and the companion explorer in the same account.

Ratecoin-explorer is the block explorer repository in the RateCoin-XRA-network account. It reads on-chain data from a local node and shows addresses, blocks and transactions in a web view. Use it to confirm a payment the wallet has not shown yet, or to check that a send reached a block. The wallet and the explorer read the same chain.

<!-- ARTICLE-BODY-BEGIN -->

## What Ratecoin-explorer is

Ratecoin-explorer is a Node.js, Express and SQLite explorer that talks to a local daemon over RPC. It caches chain data in an embedded database so pages load fast and shows the data the node has accepted. It sits in the same GitHub account as the wallet and has no connection to your keys.

The wallet view you compare it with comes from the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">latest Ratecoin Wallet release</a>, installed from that same account.

Because it uses the on-chain record, the explorer shows what the network accepted. Your wallet shows what it has downloaded so far, so a difference between them is usually a sync difference and not a lost payment.

## Look up a transaction step by step

1. Copy the transaction id or the R-prefixed address from Ratecoin Wallet.
2. Open Ratecoin-explorer and paste the value into its search field.
3. Read the confirmation count and the block height the transaction landed in.
4. Compare the amount and the address with your wallet list.

If the explorer shows the transaction and the wallet does not, the wallet is behind the chain tip. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-transaction-not-showing.md">missing transaction guide</a> lists the checks in order.

## Compare the explorer result with your wallet

A payment that confirms in a block shows in both places. A payment that is still unconfirmed shows in the explorer as pending and in your own wallet list under its sync status. Once the wallet reaches the same height, the two views agree.

If the wallet is behind, wait for the sync or fix the state that is blocking it. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-sync-time.md">guide to Ratecoin Wallet sync time</a> explains what normal progress looks like, so you can tell a slow sync from a stuck one.

When you are ready to send again, follow the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-send-xra.md">Ratecoin Wallet send guide</a> and use the transaction id from your own wallet, not one from a message.

## FAQ

### What is Ratecoin-explorer?

Ratecoin-explorer is a block explorer built with Node.js, Express and SQLite that reads on-chain data through direct RPC from a local daemon. It lives beside Ratecoin Wallet in the same GitHub account.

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

- [XRA transaction not showing in Ratecoin Wallet](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-transaction-not-showing.md)
- [How long a Ratecoin Wallet sync takes](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-sync-time.md)
- [Send XRA from Ratecoin Wallet](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-send-xra.md)
- [Download the Ratecoin Wallet release](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest)
