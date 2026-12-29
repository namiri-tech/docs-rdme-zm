---
title: 'Items: Item Classification Table'
excerpt: Find here, CSV and JSON files for the ZRA item classification codes
deprecated: false
hidden: false
metadata:
  robots: index
---
## Overview

An item classification code is an 8-digit code that identifies the type of good or service an item is. It is required as the `item_class_code` when you [create an item](ref:post_items).

Only codes on this list are accepted. The list holds only specific product codes (the most detailed level of the classification), so there is no general or catch-all code for a category: choose the code that describes the product itself. Medicines are listed by generic ingredient, never by brand name, so look up a branded product by its active ingredient. For a step-by-step method and examples, see [Which item class code should I use?](doc:which-item-class-code-should-i-use).

The full list has 149,834 codes, so it is provided as files to download and search. Each entry has two fields:

| Field       | Definition                                                |
| ----------- | --------------------------------------------------------- |
| code        | Item classification code, to be sent as `item_class_code` |
| description | Item classification name                                  |

## Item Classification Code Files

1. The CSV file containing item classification codes is accessible <Anchor label="here" target="_blank" href="https://raw.githubusercontent.com/namiri-tech/docs-rdme-zm/refs/heads/v1.0/assets/item-class-codes.csv">here</Anchor>.

   You can download the file programmatically. Below is an example using CURL via terminal:

   ```shell
   curl "https://raw.githubusercontent.com/namiri-tech/docs-rdme-zm/refs/heads/v1.0/assets/item-class-codes.csv" > item-class-codes.csv
   ```

2. The JSON file containing item classification codes is accessible <Anchor label="here" target="_blank" href="https://raw.githubusercontent.com/namiri-tech/docs-rdme-zm/refs/heads/v1.0/assets/item-class-codes.json">here</Anchor>.

   You can download the file programmatically. Below is an example using CURL via terminal:

   ```shell
   curl "https://raw.githubusercontent.com/namiri-tech/docs-rdme-zm/refs/heads/v1.0/assets/item-class-codes.json" > item-class-codes.json
   ```

## Sandbox (TEST) Item Classification Codes

Use these codes from the list when testing with a TEST business:

| Code     | Description                                  |
| -------- | -------------------------------------------- |
| 56101530 | Storage cabinets                             |
| 60121001 | Paintings                                    |
| 50192402 | Nut or mixed spreads                         |
| 50221109 | Maize or corn grain                          |
| 50201714 | Non dairy creamers                           |
| 39121441 | Electrical jumper cable                      |
| 50301564 | Pink lady apples                             |
| 72151301 | Residential painting service                 |
| 78101804 | Relocation services                          |
| 80101507 | Information technology consultation services |
| 32121706 | Resistor or capacitor R/C networks           |
