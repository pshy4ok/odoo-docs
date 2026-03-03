> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/barcode/operations/process_transfers.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/barcode/operations/process_transfers.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/barcode/operations/process_transfers.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/barcode/operations/process_transfers.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/barcode/operations/process_transfers.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/barcode/operations/process_transfers.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/barcode/operations/process_transfers.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/barcode/operations/process_transfers.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/barcode/operations/process_transfers.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/barcode/operations/process_transfers.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/barcode/operations/process_transfers.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/barcode/operations/process_transfers.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/barcode/operations/process_transfers.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/barcode/operations/process_transfers.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/barcode/operations/process_transfers.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/barcode/operations/process_transfers.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/barcode/operations/process_transfers.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/barcode/operations/process_transfers.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/barcode/operations/process_transfers.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/barcode/operations/process_transfers.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/barcode/operations/process_transfers.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](transfers_scratch.html)|
- [previous](receipts_deliveries.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Barcode](../../barcode.html)»
- [Daily operations](../operations.html)»
- [Process batch transfers]()

# Process batch transfers[](#process-batch-transfers)

The Odoo** Barcode** app can be used to process* Batch*,*Wave*, and* Cluster* transfers that are created in the** Inventory** app.

See also

 This document covers the steps to process transfers in the** Barcode** app. Instructions on creating transfers can be found below:

- 

[Batch picking](../../inventory/shipping_receiving/picking_methods/batch.html)

- 

[Wave transfers](../../inventory/shipping_receiving/picking_methods/wave.html)

- 

[Cluster picking](../../inventory/shipping_receiving/picking_methods/cluster.html)

## Process the batch[](#process-the-batch)

First, navigate to Barcode app ‣ Operations and select an operation type (like delivery orders) grouped into batches. From here, select the card for the appropriate batch transfer, and click the BATCH smart button.

On the batch transfer screen, the products in the picking are grouped by location, and each line is color-coded to associate products in the same picking together.

Then, follow the prompt to Scan the source location barcode for the storage location of the first product. Scan the barcode for the product and package to process the transfer. To record multiple quantities, click the**(edit)icon, and enter the required quantities for the picking.

Repeat this for all products, and click the Validate button to mark the transfer as Done.

Note

 After creating a batch transfer and assigning a package to a picking, Odoo suggests the specified package by displaying the name* in italics* under the product name, ensuring pickers place products into the correct boxes.

Products from the same order are labeled with the same color on the left. Completed pickings are highlighted in green.

Example

 In a batch transfer for 2` Cabinet with Doors`, 3` Acoustic Bloc Screens`, and 4` Four Person Desks`, the` 3/3` and` 4/4` Units indicate that the last two product pickings are complete.

`1/2` units of the` Cabinet with Doors` has already been picked, and after scanning the product barcode for the second cabinet, Odoo prompts the user to` Scan a serial number` to record the unique serial number for[ product tracking](../../inventory/product_management/product_tracking/serial_numbers.html#inventory-product-management-enable-lots).
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/barcode/operations/process_transfers.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](transfers_scratch.html)|
- [previous](receipts_deliveries.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Barcode](../../barcode.html)»
- [Daily operations](../operations.html)»
- [Process batch transfers]()