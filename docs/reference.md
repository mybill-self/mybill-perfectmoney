# Perfect Money integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `perfectmoney`
- Class: `Modules\PaymentGateways\Perfectmoney\PerfectmoneyGateway`
- Installed path: `modules/payment-gateways/perfectmoney/PerfectmoneyGateway.php`

## Features

- `webhooks` — signed webhook notifications

## Settings

- `payee_account` (text), required — Perfect Money Account. Your USD (U...) or EUR (E...) account number that receives the money.
- `passphrase` (password), required — Alternate Passphrase. Set it in Settings > Alternate Passphrase in your Perfect Money account. Without it the callback cannot be verified.
- `payee_name` (text) — Payee name shown at checkout

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
