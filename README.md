# Perfect Money for MyBill

Perfect Money e-currency payments. The status callback is verified with the V2 hash built from your alternate passphrase.

This is the official Perfect Money payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- Perfect Money website: https://perfectmoney.com
- Perfect Money API documentation: https://perfectmoney.com/sci.html

## What it does

- Signed webhook notifications

## Supported currencies

USD and EUR

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **Perfect Money** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the Perfect Money credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Perfect Money Account | text | Yes |
| Alternate Passphrase | password | Yes |
| Payee name shown at checkout | text | No |

- **Perfect Money Account** — Your USD (U...) or EUR (E...) account number that receives the money.
- **Alternate Passphrase** — Set it in Settings > Alternate Passphrase in your Perfect Money account. Without it the callback cannot be verified.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-perfectmoney/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
