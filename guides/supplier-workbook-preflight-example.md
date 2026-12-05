# Supplier spreadsheet preflight: three rows to check before you import

A small, original example for anyone moving supplier data into a Shopify catalog. It does not require an app, a login, or a purchase. The data below is synthetic.

![The same display can be two different SKUs: text 00123 can pass review; numeric 123 displayed as 00123 needs confirmation.](assets/supplier-workbook-preflight.png)

## One worksheet, three decisions

| Row | Supplier cell | Stored or calculated value | What to do |
| --- | --- | --- | --- |
| 2 | SKU displays `00123` | The cell stores the text `00123`. | Keep the exact string. If it maps uniquely to the intended variant, take it forward for review. |
| 3 | SKU also displays `00123` | The cell stores numeric `123` with the format `00000`. | Hold. Ask which identifier the supplier intended. Padding this row would collide with row 2. |
| 4 | The price displays `17.00` | Formula `=14+3`, saved result `17`. | Hold until the supplier confirms the current value **and currency**. A stored result is not a fresh calculation or approval. |

**Reconcile before handing the file to an importer:** 3 input rows = 1 review candidate + 2 holds. A candidate is not a production-ready row. Compare it with a fresh product export and verify the existing handle and the full variant option values. Nothing is changed on a live store for this exercise.

Use this hold-register header in your own worksheet or as one line in a UTF-8 CSV:

```csv
source_row,source_cell,field,stored_value,display_value,hold_reason,supplier_question,status
```

When you open the CSV in a spreadsheet app, import SKU and barcode columns as **text**. Double-clicking the file can let the app guess types and change leading zeros before you even see the data.

Shopify’s [current official product CSV guide](https://help.shopify.com/en/manual/products/import-export/using-csv) explains that variant-related updates also need the corresponding option fields. Review the current template before a small controlled test; never use the table above as an import file.

### If you use Matrixify

An OK Dry Run is not proof that the intended variant was matched. Matrixify documents that [forced SKU matching](https://matrixify.app/tutorials/force-to-identify-shopify-products-by-variants/) can affect every variant with that SKU; [Dry Run](https://matrixify.app/documentation/matrixify-import-export-job-options/) primarily checks structure and format without changing the store. Keep pasted identifiers as literal text, compare against a fresh export, and hold rows with zero or multiple matches. Where you can verify an exact existing variant, use its exported variant ID. The numeric-formatted example above has not been tested against a live Matrixify import.

### Free variant comparison for the next step

[Download Variant Guard (one offline HTML file)](./assets/variant-guard.html). Use GitHub’s **Download raw file** button to save it, then open it on your device. The tool sends nothing and requires neither a store login nor a purchase. Try the synthetic demo: one product row matches exactly, one changed option value is held, and one SKU that has lost leading zeroes is held.

This comparison does not edit a CSV, validate every column, or predict what Shopify will do. Check the current official instructions and verify a small subset before a production import.

**Optional paid companion:** [Before You Import ($12, one-time)](https://tindeth.gumroad.com/l/supplier-workbook-preflight?utm_source=github&utm_medium=owned_resources&utm_campaign=supplier_preflight&utm_content=free_three_row_example) has a verified ten-row synthetic example, six short sections and the copyable variant, change-log and release templates. **Disclosure:** the maintainer’s Teust/Tindeth account sells the companion. This free exercise works on its own and is not Shopify-endorsed.
