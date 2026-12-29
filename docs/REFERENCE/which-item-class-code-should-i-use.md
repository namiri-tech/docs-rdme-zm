---
title: Which item class code should I use?
excerpt: How to find the right ZRA item classification code for a product or service
deprecated: false
hidden: false
metadata:
  robots: index
---
An `item_class_code` is required when you [create an item](ref:post_items). ZRA uses a subset of the United Nations Standard Products and Services Code (UNSPSC), a global standard for classifying products and services.

<Callout icon="❗️" theme="error">
  Only codes on the ZRA list are accepted

  Use a code from the [Item Classification Table](doc:items-item-classification-table). A code that is not on the list is refused, even if it is a valid UNSPSC code.
</Callout>

## How the codes work

Every code has 8 digits, made of four levels of 2 digits each:

| Level     | Digits     | Covers                                                    |
| :-------- | :--------- | :-------------------------------------------------------- |
| Segment   | `42xxxxxx` | Medical equipment, accessories and supplies               |
| Family    | `4214xxxx` | Patient care and treatment products and supplies          |
| Class     | `421429xx` | Eyewear: eyeglasses, lenses, frames, hardware, sunglasses |
| Commodity | `42142903` | Eyeglass frames                                           |

The ZRA list holds only commodity codes, the most specific level. There are no general or catch-all codes: no code ends in `00`, and there is no code for "goods", "services" or "other". Every item needs the code that describes the product or service itself.

All item types (Raw Material, Finished Product and Service) are classified this way.

## Find the right code

1. **Describe what the item is, not what it is called.** Brand names are not on the list. "Rayban Aviator" is sunglasses; "Arinate" is artesunate, an antimalarial.
2. **Search the list for that description.** Download the [CSV or JSON file](doc:items-item-classification-table) and search for a keyword anywhere in the description, not as the whole description. Some entries hold two names, such as `51381701` "Acetaminophen or paracetamol".
3. **If nothing matches, try other words.** Use synonyms, the singular form, a shorter part of the name, or the US term (the list uses US spelling and names in places, such as "Acetaminophen" for paracetamol and "Diapers" for nappies).
4. **If still nothing matches, look up the product in UNSPSC.** Search the <Anchor target="_blank" href="https://www.ungm.org/public/unspsc">UN UNSPSC reference</Anchor>. If the code it gives is on the ZRA list, use it. If not, search the ZRA list for codes that start with its first 6 digits (the same class), then its first 4 digits (the same family), and pick the closest by definition.
5. **Use one code for every variant.** The code describes the type of product, so all brands, sizes and pack sizes of the same product share it.

To search the CSV file from a terminal:

```shell
curl -s "https://raw.githubusercontent.com/namiri-tech/docs-rdme-zm/refs/heads/v1.0/assets/item-class-codes.csv" > item-class-codes.csv

# Search by keyword (case-insensitive)
grep -i "eyeglass" item-class-codes.csv

# List every code in a class (first 6 digits)
grep "^421429" item-class-codes.csv
```

## Examples

### Reading glasses

1. A search for "reading glasses" returns nothing.
2. A search for "eyeglass" returns the class `421429`:

   | Code     | Description       |
   | :------- | :---------------- |
   | 42142901 | Eyeglasses        |
   | 42142902 | Eyeglass lenses   |
   | 42142903 | Eyeglass frames   |
   | 42142904 | Eyeglass hardware |
   | 42142905 | Sunglasses        |

3. Reading glasses are complete eyeglasses, so use `42142901`.

### Medicines

Medicines (segment `51`) are listed by generic ingredient, never by brand. Find the active ingredient on the packaging or in the Zambia Medicines Regulatory Authority (ZAMRA) register of medicines, then search for it.

| Product                          | Search for              | Code       | Description                  |
| :------------------------------- | :---------------------- | :--------- | :--------------------------- |
| Any plain paracetamol, any brand | paracetamol             | `51381701` | Acetaminophen or paracetamol |
| Paracetamol with codeine         | acetaminophen/codeine   | `51373310` | Acetaminophen/codeine        |
| Arinate (artesunate)             | artesunate              | `51101914` | Artesunate                   |
| Artemether with lumefantrine     | artemether/lumefantrine | `51102901` | Artemether/lumefantrine      |
| Ciprofloxacin tablets, any brand | ciprofloxacin           | `51282909` | Ciprofloxacin                |

A combination product has its own code that names every ingredient. Match on all of them, not only the first.

Watch for these when matching medicines:

- **Salt and form variants.** Some ingredients have more than one entry, such as `51183505` "Metformin" and `51183510` "Metformin hydrochloride". Use the one that matches the ingredient as stated on the pack.
- **Lookalike codes outside medicines.** A drug name also appears in codes that are not medicines for sale, such as lab tests (`41151701` "Acetaminophen test system"), metabolites (`51381703` "Acetaminophen glucuronide") and diagnosis services (`85432903` "The diagnosis of poisoning by antimalarials..."). A medicine sold over the counter or on prescription is in segment `51`.
- **Non-medicine stock.** Pharmacies also sell products outside segment `51`: personal care starts with `53` (e.g. `53131606` Deodorants, `53102313` Disposable diapers), medical supplies with `42` (e.g. `42141503` Skin preparation wipes), and food and supplements with `50`.

## Mapping a large catalogue

If you have thousands of items to classify, such as a pharmacy register, a brand-by-brand search will be slow and will miss most items. This approach works better:

1. **Add a generic description to each item first.** For medicines, add the generic ingredient next to each brand. Sources: the ZAMRA register of medicines, supplier invoices and price lists, your stock system, and your pharmacist.
2. **Remove strength, dosage form and pack size**, then group the items. "Brand A 500mg tabs 10s", "Brand A 250mg" and "Brand B 500mg" are all one product type with one code, so thousands of items usually come down to far fewer unique products.
3. **Match each group against the list in stages:** exact match on the description, then a keyword search anywhere in the description (with synonyms and US names), then a manual look-up. Record how each match was made so that a specialist, such as a pharmacist, can review anything that wasn't an exact match.
4. **Start with your best sellers.** An item needs a code before you can sell it, so classify the items that sell most first and work through the rest in batches.
5. **Apply the group's code to every item in it**, then create the items.

### Other common items

| Item               | Code       | Description                                  |
| :----------------- | :--------- | :------------------------------------------- |
| Laptop             | `43211503` | Notebook computer                            |
| Desktop computer   | `43211507` | Desktop computer                             |
| Mobile phone       | `43191501` | Mobile phones                                |
| Fresh bread        | `50181901` | Fresh bread                                  |
| Disposable nappies | `53102313` | Disposable diapers                           |
| Deodorant          | `53131606` | Deodorants                                   |
| IT consulting      | `80101507` | Information technology consultation services |

## On the API

Send the code as a string in `item_class_code`:

```json
{
  "item_class_code": "42142901",
  "item_type_code": "2",
  "item_name": "Reading glasses +2.0",
  ...
}
```

<Callout icon="📘" theme="info">
  Testing with a TEST business

  Use the sandbox codes listed on the [Item Classification Table](doc:items-item-classification-table) page.
</Callout>
