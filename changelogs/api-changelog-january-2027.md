---
title: '# API ChangeLog - January 2027'
author: Rebeccah Wambui
hidden: false
published_at: '2026-12-29T09:36:51.678Z'
---
**Changed:** VAT rate, sale and note validation.<br />**Added:** value credit notes, service charge, insurance, non-resident buyers and sync errors

# Summary

This release aligns the DigiTax Zambia API with ZRA's latest Smart Invoice requirements. Endpoints and request field names stay the same, but some requests that were accepted before are now refused. **Review "Breaking Changes" before the release date.**

### Action Checklist

- Send `cash_discount_amount` when crediting a sale that had a cash discount.
- Wait for a sale to reach status `completed` before issuing a credit note.
- Send `customer_name` the first time you use a `customer_tpin`.
- Send separate debit notes for items already on the sale and items that were not.
- Replace any hardcoded 16% VAT rate.
- You don't need to use the new response and callback fields. If your system rejects fields it doesn't recognise, update it before 31 December 2026, or it may fail to process callbacks for sales that ZRA has accepted. See "New Response and Callback Fields" for the list.

### Breaking Changes

Refused requests return `400` for invalid values, or `412` when the request conflicts with the state of the sale or item.

#### Credit notes: `POST /credit-notes`

- **Cash discounts:** a sale's credit notes can't total more than was paid after its cash discount. To reverse the sale in full, send its `cash_discount_amount`.&#x20;
- **Sale status:** the original sale must be `completed`. Wait for the `sale.sync` callback, or check `GET /sales/{sale_id}`.&#x20;
- **VAT category B items:** the unit price can't be lower than the price the item was sold at, or than what earlier credit notes left for each unit. The discount can't exceed the one on the sale. To credit part of the price, use a `VALUE` credit note.

Example: fully reversing a sale of 100.00 that had a cash discount of 10.00.

```json
{
  "sale_id": "sale_01HCS61G7V3KC6",
  "return_date": "2027-01-05",
  "refund_reason_code": "01",
  "trader_invoice_number": "CN-0001",
  "cash_discount_amount": 10,
  "items": [
    {
      "item_id": "item_01HG7V3KC6",
      "quantity": 1,
      "unit_price": 100,
      "package_unit_quantity": 1,
      "discount_rate": 0,
      "discount_amount": 0,
      "total_amount": 100
    }
  ]
}
```

#### Debit notes: `POST /debit-notes`

- **Items:** one debit note can't combine items already on the sale with items that were not on it. Send one debit note for each group.
- **New items:** an item that was not on the sale must have synced with ZRA first.
- **VAT category B items:** an item already on the sale can't be charged below the price it was sold at.

#### Sales: `POST /sales`

- **Customer name:** `customer_name` is required the first time a `customer_tpin` is used.
- **Cash discount:** `cash_discount_amount` can't be negative, and must be less than the sale's total before the discount.

#### Customers: `POST /customers`

- `customer_name` can't be blank.

#### Stock, imports and purchases

- `PUT /stock/adjust`**:** `quantity` must be greater than 0. Use `action` to add or deduct stock.
- `PUT /imports/{import_id}/link` and `PUT /purchases/{purchase_id}/link-items`**:** `quantity` can't be negative.

#### Receipt details: `GET /sales/{business_id}/{trader_invoice_number}`

- `email` and `phone` in `customer_details` are always empty, to protect customers' personal data. `name` and `pin` are still returned. Applies to live businesses from 1 February 2027.

### Changed Calculations

These changes don't cause errors, but the amounts we return may differ from the ones you calculate.

- **VAT rate:** VAT categories `A`, `B` and `RVAT` move from 16% to **16.5%** for sales with a `sale_date` from 1 January 2027. Prices include VAT, so totals stay the same and the VAT portion rises.

| Total, VAT included | VAT at 16% | VAT at 16.5% |
| ------------------- | ---------- | ------------ |
| 100.00              | 13.7931    | 14.1631      |

- **VAT category B discounts:** a line discount is now deducted from the line total. Before, it was left out of the calculation.
- **Turnover tax:** `taxable_amount_tot` in a sale's tax summary now returns the taxable amount. Before, it returned the tax amount.

### Added

All of these are optional.

- **Value credit notes:** set `kind` to `VALUE` on `POST /credit-notes` to credit an amount without returning goods. Each item needs only `item_id` and `total_amount`. No tax is reversed and stock doesn't change. The default is `RETURN`. Value credit notes have `receipt_type_code` `V`.
- **Adjustment reason:** `adjustment_reason` on credit and debit notes, up to 100 characters.
- **Fractional quantities:** credit and debit note items accept quantities such as `0.5`.
- **Service charge:** set `service_charge` on an item to add ZRA's 10% service charge when it is sold. It is added to the sale's total and returned as `service_charge_amount`.
- **Insurance:** set `insurable` on an item, then send `insurance` on a sale line to record the part an insurer pays.
- **Buyer residence:** `customer_type` on sales accepts `RESIDENT`, `NON_RESIDENT` or `TRANSPORTER`. `NON_RESIDENT` also requires `non_resident` travel details.
- **ZRA reward draw:** on a sale without a customer, a Zambian mobile number in `customer_phone` enters the buyer into ZRA's draw while it is running. ZRA's reply is returned as `reward_message`.
- **Sync errors:** sales return `sync_error` with a `code`, `message` and `detail` when ZRA rejects them. Failed syncs don't trigger a callback, so check the status of sales that stay unconfirmed.
- **Turnover tax:** service items can use `TOT` as their `vat_category_code`. They can't be sold with VAT items on one sale, or on export or LPO sales.

Example: a value credit note of 20.00.

```json
{
  "kind": "VALUE",
  "sale_id": "sale_01HC3J1VVVM05YCTS61G7V3KC6",
  "return_date": "2027-01-05",
  "refund_reason_code": "01",
  "adjustment_reason": "Agreed rebate",
  "trader_invoice_number": "CN-0002",
  "items": [
    {
      "item_id": "item_01HC3J1VVVM05YCTS61G7V3KC6",
      "total_amount": 20
    }
  ]
}
```

### New Response and Callback Fields

These are returned to all businesses. No existing fields are removed.

#### Sales, credit notes and debit notes

Returned by the `/sales`, `/credit-notes` and `/debit-notes` endpoints, and in the `sale.sync` callback unless noted.

| Field                                                    | Returned when                                                                                                                                                                                        |
| -------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `credit_note_kind`                                       | Always, on credit notes: `RETURN` or `VALUE`                                                                                                                                                         |
| `reward_message`                                         | ZRA replied about its reward draw                                                                                                                                                                    |
| `service_charge_amount`, `service_charge_taxable_amount` | An item on the sale has a service charge                                                                                                                                                             |
| `adjustment_reason`                                      | You sent one on the credit or debit note                                                                                                                                                             |
| `customer_type`                                          | You sent one on the sale                                                                                                                                                                             |
| `non_resident`                                           | The buyer is a non-resident. Contains `travel_purpose_code`, `origin_country_code`, `permanent_residence_country_code`, `permanent_residence_address`, `booking_agent_name` and `tour_package_names` |
| `insurance`, on each item in `item_list`                 | You sent it on the item. Contains `insurer_code`, `insurer_name` and `amount`                                                                                                                        |
| `sync_error` (responses only)                            | ZRA rejected the last sync. Contains `code`, `message` and `detail`                                                                                                                                  |

#### `sale.sync` callback only

| Field                                                               | Returned when                    |
| ------------------------------------------------------------------- | -------------------------------- |
| `tot_tax_amount`, `tot_taxable_amount`, on each item in `item_list` | Always. `0` without turnover tax |
| `tax_amount_tot`, `taxable_amount_tot`, in `sales_tax_summary`      | Always. `0` without turnover tax |
| `service_charge`, on each item in `item_list`                       | The item has a service charge    |

API responses already include the turnover tax fields. The `item.sync` callback has no new fields.

#### Items

Returned by the `/items` endpoints.

| Field            | Returned when             |
| ---------------- | ------------------------- |
| `service_charge` | Always: `true` or `false` |
| `insurable`      | Always: `true` or `false` |

#### Receipt details: `GET /sales/{business_id}/{trader_invoice_number}`

| Field                                                    | Returned when                            |
| -------------------------------------------------------- | ---------------------------------------- |
| `reward_message`                                         | ZRA replied about its reward draw        |
| `service_charge_amount`, `service_charge_taxable_amount` | An item on the sale has a service charge |

### Relaxed Validation

- When you send both a discount rate and a discount amount, they now need to agree to within 0.01 instead of exactly.

### Deprecated

- `tot_category_code`**:** use `vat_category_code` with the value `TOT` for new turnover tax service items. Existing items keep working.

### Backward Compatibility

- This release contains **breaking changes**, listed above.
- Sale responses and callbacks include new fields. Integrations that reject unknown fields must be updated to accept them.

### Support

Questions about this release? Contact [support@namiri.tech](mailto:support@namiri.tech).