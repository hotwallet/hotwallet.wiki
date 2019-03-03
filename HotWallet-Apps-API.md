<div width="100%" style="padding:25px 0; background-color:#1c242a;">
  <img style="display: block; margin:auto;" src="https://hotwallet.com/hotwallet-144x144.png" />
</div>

[HotWallet](https://hotwallet.com) is an open source wallet management app for Android, iOS and web&mdash;and has an app store for third-party integrations.

### Submit your app

HotWallet apps are web apps served via [GitHub Pages](https://pages.github.com). To submit your app:

1. Create a GitHub repo with the prefix `hotwallet-app-`
    - i.e. [hotwallet-app-news](https://github.com/hotwallet/hotwallet-app-news)
2. Add the following to your `docs/index.html`
    ```html
    <script src="https://hotwallet.com/app.js"></script>
    ```
3. Create [`hotwallet.json`]() in the root of your GitHub repository
4. Publish your app on GitHub Pages in the [`/docs` folder](https://help.github.com/articles/configuring-a-publishing-source-for-github-pages/#publishing-your-github-pages-site-from-a-docs-folder-on-your-master-branch)
5. When your app is approved, it will be available on the [Apps](https://hotwallet.com/apps) page!

> Feel free to chat with us in our [Telegram channel](https://t.me/hotwalletapp)

---
### API

The following is the current proposed API:

---

### Accounts

Since users are anonymous, the following crypto toolkit is available for identifying accounts:

- `HotWallet.Account.getPublicKey()`
- `HotWallet.Account.signMessage({ message })`
- `HotWallet.Account.verifyMessage({ publicKey, message, signature })`
- `HotWallet.Account.encryptMessage({ message })`
- `HotWallet.Account.decryptMessage({ encryptedMessage })`

### Prices

- `HotWallet.Prices.get({ symbols })`

### Permissions

##### `wallets.read` - Read-only access to wallets

- `HotWallet.Wallets.getWallets()`
- `HotWallet.Wallets.getWallet({ walletId })`
- `HotWallet.Wallets.getBalances()`
- `HotWallet.Wallets.getUnusedAddress()`
- `HotWallet.Wallets.reserveAddress({ address })`
- `HotWallet.Wallets.unreserveAddress({ address })`
- `Wallet.getTransactions()`
- `Wallet.verifyMessage({ publicKey, message, signature })`

##### `transactions.full` - Full access to manually entered transactions

- `HotWallet.Transactions.update()`
- `HotWallet.Transactions.delete()`
- `HotWallet.Transactions.create()`

##### `wallets.same` - Full access to wallets created by the same app

- `HotWallet.Transactions.update()`
- `HotWallet.Transactions.delete()`
- `HotWallet.Transactions.create()`
- `HotWallet.Wallets.create()`
- `Wallet.rename({ name })`
- `Wallet.sendPayment({ amount, address })`
- `Wallet.delete()`

##### `wallets.full` - Full access to wallets

- `Wallet.create()`
- `Wallet.rename({ name })`
- `Wallet.signMessage({ message })`
- `Wallet.sendPayment({ amount, address })`
- `Wallet.delete()`

> Note: These actions will always prompt for confirmation from the user.