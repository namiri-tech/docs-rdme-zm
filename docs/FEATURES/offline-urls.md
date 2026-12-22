---
title: Offline URLs
deprecated: false
hidden: false
icon: far fa-link-broken
metadata:
  robots: index
---
# Overview for offline URLs

To promptly update a customer or a business about a sale's progress, sync to ZRA; DigiTax has a new offline URL feature.

Meaning that when integrating, you can formulate a QR code immediately to mitigate the following scenarios where:

* Your system is running offline
* Your system has an intermittent connection to DigiTax API
* There's extended downtime on ZRA, and we have not resolved the transaction on the DigiTax API side

## Format

The offline URL is in the format `https://receipt.dg.tax/r`/`<business_id>`/`<trader_invoice_number>`

Example: [https://receipt.dg.tax/zm/business_01M8R74M1K3SHEC61JQXY6V574/SAL26-356-093311692-NBUC8K](https://receipt.dg.tax/zm/business_01M8R74M1K3SHEC61JQXY6V574/SAL26-356-093311692-NBUC8K)- `https://receipt.dg.tax/r/business_01M8R74M1K3SHEC61JQXY6V574/SAL26-356-093311692-NBUC8K`

## How do I get my `business_id`?

There are two ways: via the DigiTax Dashboard and via the API.

### Via the DigiTax Dashboard

`business_id` is the alphanumeric value in the path when logged into the dashboard and viewing your business account.

Example:

If your current URL (if you are already in a business on the DigiTax dashboard) is `https://digitax.tech/dashboard/businesses/business_01M8R74M1K3SHEC61JQXY6V574/sales` then:

The business_id would be **`business_01M8R74M1K3SHEC61JQXY6V574`** which:

* is after the "_.../businesses/_"
* and has a prefix "business_"

<Image src="https://files.readme.io/a98903c7f424e2cebc58acffe79322576e3add1d59345d135e9392158658e1c8-Screenshot_2026-12-22_at_12.36.18.png" border={true} framed={true} />

## What is the `trader_invoice_number`?

The `trader_invoice_number` is the alphanumeric identifier you generate or pick from your system to tie an invoice in your records (or system records) with an invoice on DigiTax and consequently on ZRA.

> A maximum of 50 characters is allowed!
>
> 🚧 Currently, for offline URL to work the `<trader_invoice_number>` should only have characters that are safe to use in URLs without URL encoding.
>
> These are:
>
> * Alphanumeric characters: A-Z, a-z, 0-9
> * Hyphen: -
> * Underscore: _
> * Period (dot): .
> * Comma: ,

## Completed status

If the transaction is complete, like the one above, you have a link to view the ZRA verification.
URL of a complete transaction.

See the screenshot below.

<Image src="https://files.readme.io/fc0f1b0af3e32d953988f5fdd0aa7b1bda2d42a727b5e2cb5a28ceae6e7bb951-Screenshot_2026-12-22_at_12.41.06.png" border={true} framed={true} />

## Other statuses

If the transaction is yet to be received on DigiTax, we get a page similar to the screenshot below - No sales details and no ZRA link.

* URL of a non-existing (from DigiTax's perspective) transaction: \<[https://receipt.dg.tax/zm/business_01M8R74M1K3SHEC61JQXY6V574/00](https://receipt.dg.tax/zm/business_01M8R74M1K3SHEC61JQXY6V574/00)>
  See the screenshot below.

<Image src="https://files.readme.io/288be2e59ec110faf9fce310890d11926621a34594444a4982b86d4372e5e883-Screenshot_2026-12-22_at_12.41.22.png" border={true} framed={true} />
