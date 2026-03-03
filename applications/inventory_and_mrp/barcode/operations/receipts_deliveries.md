> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/barcode/operations/receipts_deliveries.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/barcode/operations/receipts_deliveries.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/barcode/operations/receipts_deliveries.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/barcode/operations/receipts_deliveries.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/barcode/operations/receipts_deliveries.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/barcode/operations/receipts_deliveries.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/barcode/operations/receipts_deliveries.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/barcode/operations/receipts_deliveries.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/barcode/operations/receipts_deliveries.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/barcode/operations/receipts_deliveries.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/barcode/operations/receipts_deliveries.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/barcode/operations/receipts_deliveries.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/barcode/operations/receipts_deliveries.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/barcode/operations/receipts_deliveries.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/barcode/operations/receipts_deliveries.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/barcode/operations/receipts_deliveries.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/barcode/operations/receipts_deliveries.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/barcode/operations/receipts_deliveries.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/barcode/operations/receipts_deliveries.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/barcode/operations/receipts_deliveries.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/barcode/operations/receipts_deliveries.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](process_transfers.html)|
- [previous](adjustments.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Barcode](../../barcode.html)»
- [Daily operations](../operations.html)»
- [Process receipts and deliveries with barcodes]()

# Process receipts and deliveries with barcodes[](#process-receipts-and-deliveries-with-barcodes)

The** Barcode** app can be used to process receipts, deliveries, and other types of operations in real time using a barcode scanner or the Odoo mobile app.

This makes it possible to process operations on the warehouse floor when they happen, instead of having to wait to validate transfers from a computer. This real-time processing ensures barcodes are accurately assigned to the correct products, packaging, transfers, locations, and more, reducing errors and keeping inventory data in sync.

## Enable Barcode app[](#enable-barcode-app)

To use the** Barcode** app to process transfers, it must be installed by enabling the feature from the settings of the** Inventory** app.

To do so, navigate to Inventory app ‣ Configuration ‣ Settings. Then, scroll down to the* Barcode* section, and select the checkbox next to the Barcode Scanner feature.

After the checkbox is selected, click Save at the top of the page to save changes.

After the page has refreshed, a new option is displayed under the Barcode Scanner feature:Barcode Nomenclature(with a corresponding drop-down menu). Select either:

- 

Default Nomenclature: The barcode actions using UPC and EAN, detailed in the default nomenclature list, are available for use. By default, Odoo automatically handles UPC/EAN conversion.

- 

Default GS1 Nomenclature: Scan barcodes of sealed boxes and identify essential product information, such as Global Trade Item Numbers (GTINs), lot number, quantity information, and more.

There is also a Configure Product Barcodes internal link arrow, and a set of Print buttons for printing barcode commands and operation types, as well as a barcode demo sheet.

See also

- 

[ Default barcode nomenclature](barcode_nomenclature.html)

- 

[GS1 barcode nomenclature](gs1_nomenclature.html)

- 

[Barcode scanner setup](../setup/hardware.html)

- 

[Product and location barcodes](../setup/software.html)

## Scan barcodes for receipts[](#scan-barcodes-for-receipts)

Purchase orders (POs) are used to process warehouse receipts for incoming products and product packagings. First, create a request for quotation, then confirm it to create a PO.

See also

[ Requests for quotation](../../purchase/manage_deals/rfq.html)

To process and scan barcodes for warehouse receipts, navigate to the** Barcode** app.

Once inside the** Barcode** app, a Barcode Scanner screen displaying different options is presented.

To process receipts, click the Operations button at the bottom of the screen. The Operations overview page opens.

From this page, tap the Receipts card to view all outstanding receipts. Then, select the desired receipt operation to process. This navigates to the barcode transfer screen.

Note

 If* only* using a barcode scanner or the Odoo mobile app, scan each barcode transfer for the corresponding operation type to process them. Once scanned, the products that are part of an existing transfer can be scanned, and new products can be added to the transfer, as well. Once all products have been scanned, validate the transfer to proceed with the stock moves.

From this screen, an overview of all receipts to process within that transfer (**WH/IN/000XX**) is shown. At the bottom of the screen, there are options to Add Product or Validate, depending on whether products need to be added to the operation, or if the whole operation should be validated at once. If the* Packages* setting is enabled in the Inventory settings, the Put in Pack button is also available.

To process and scan each product individually, scan a product or product packaging, or choose a specific product line. Click the+#button (for example,`+10`) to indicate receipt of that product.

### Editing a product line[](#editing-a-product-line)

To manually adjust received quantities for a product, click the**(pencil)icon to open a new screen to edit that product line.

On this screen, the product that’s being received is listed. Under the product name, edit the Quantity line. Change the` 0.00` in the line to the desired quantity, or click the+#button (for example,`+12`) to automatically fill the quantity ordered from the PO.

Additionally, click the+1 and-1 buttons to add or subtract quantity of the product. Click the product packaging button (for example,`6-pack`) to add a product packaging. Click the number keys to add quantity.

Below the quantity buttons is the Location line, which reads` WH/Stock` by default, unless another* location* is listed on the product itself. Click this line to reveal a drop-down menu of additional locations to choose from.

Once ready, click Confirm to confirm the changes made to the product line.

Example

 In the reception operation` WH/IN/00013`,`12 Units` of the` Soda Can` product is expected to be received.`[SODA-SINGLE-CAN]`is the barcode set on the product form. Warehouse employees can scan the barcode of the` Soda Can` product to receive one unit, or because they can be purchased in 6-pack packaging, they can scan the packaging barcode. Alternatively, they can click the**(pencil)icon to manually enter the received quantities.

### Validating the transfer[](#validating-the-transfer)

If not all products were scanned or manually entered from the pencil icon, click the+#button on the product line for the products being received, or scan the product or product packaging barcode.

Finally, click Validate. The receipt is processed, and the** Barcode** app can be closed.

## Scan barcodes for delivery orders[](#scan-barcodes-for-delivery-orders)

To process warehouse deliveries for outgoing products, a sales order (SO) must be created to create a delivery operation to process. First, create a quotation, then confirm it to create the SO.

See also

[ Create quotations](../../../sales/sales/sales_quotations/create_quotations.html)

To process and scan barcodes for warehouse deliveries, navigate to the Barcode app.

In the** Barcode** app, a Barcode Scanner screen displaying different options opens. To process deliveries, click the Operations button at the bottom of the screen. This opens an Operations overview page.

On this page, click the Delivery Orders card to view all outstanding deliveries.

Select the desired delivery order to process. This navigates to the barcode transfer screen.

On this screen, first scan the source location of the products to deliver. Then, review the overview of all products and packagings to process within that transfer (**WH/OUT/000XX**). At the bottom of the screen, there are buttons to Add Product or Validate, depending on whether products need to be added to the operation, or if the whole operation should be validated at once.

To process and scan each product individually, choose a specific product line. Scan a product or product packaging, or click the+#(for example,`+6`) button to indicate delivery of that product.

### Editing a product line[](#id1)

To manually adjust quantities for a product, click the**(pencil)icon to open a new screen to edit that product line.

The product that’s being delivered is listed on this screen. Under the product name, edit the Quantity line. Change the` 0.00` in the line to the desired quantity, or click the+#button (for example,`+6`) to automatically fill the quantity ordered from the SO. If the product is sold in a packaging, click the packaging button (for example,`6-pack`). Alternatively, click the+1 and-1 buttons to add or subtract quantity of the product.

Below the quantity buttons is the Source Location line, which reads` WH/Stock` by default, unless the product is stored in a different location. This is the location that the product is being pulled from for delivery. Click this line to reveal a menu of additional locations to choose from (if this product is stored in multiple locations in the warehouse).

Tip

 For warehouses that have multiple different storage locations, putaway rules, and removal strategies, additional steps can be added for various operation types, while using the** Barcode** app.

When ready, click Confirm to confirm the changes made to the product line.

### Validating the delivery[](#validating-the-delivery)

If not all products or product packagings have been scanned or entered on the overview page, scan the products or packagings, or click the+#button on the product line for the products. Finally, click Validate. The delivery is processed, and the** Barcode** app can be closed.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/barcode/operations/receipts_deliveries.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](process_transfers.html)|
- [previous](adjustments.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Barcode](../../barcode.html)»
- [Daily operations](../operations.html)»
- [Process receipts and deliveries with barcodes]()