> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/barcode/setup/serial_numbers_lots.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/barcode/setup/serial_numbers_lots.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/barcode/setup/serial_numbers_lots.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/barcode/setup/serial_numbers_lots.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/barcode/setup/serial_numbers_lots.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/barcode/setup/serial_numbers_lots.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/barcode/setup/serial_numbers_lots.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/barcode/setup/serial_numbers_lots.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/barcode/setup/serial_numbers_lots.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/barcode/setup/serial_numbers_lots.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/barcode/setup/serial_numbers_lots.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/barcode/setup/serial_numbers_lots.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/barcode/setup/serial_numbers_lots.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/barcode/setup/serial_numbers_lots.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/barcode/setup/serial_numbers_lots.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/barcode/setup/serial_numbers_lots.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/barcode/setup/serial_numbers_lots.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/barcode/setup/serial_numbers_lots.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/barcode/setup/serial_numbers_lots.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/barcode/setup/serial_numbers_lots.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/barcode/setup/serial_numbers_lots.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](operation_types.html)|
- [previous](barcodelookup.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Barcode](../../barcode.html)»
- [Setup](../setup.html)»
- [Barcodes for lot and serial numbers]()

# Barcodes for lot and serial numbers[](#barcodes-for-lot-and-serial-numbers)

The** Barcode** app saves time and prevents user errors while handling[ lot](../../inventory/product_management/product_tracking/lots.html)and[ serial numbers](../../inventory/product_management/product_tracking/serial_numbers.html). Instead of typing long sequences of characters, print and scan barcodes instead.

## Configuration[](#configuration)

To use lot or serial numbers:

- 

They must be enabled in the database.

- 

Tracking by lot or serial number must be selected for each product.

See the[ serial numbers documentation](../../inventory/product_management/product_tracking/serial_numbers.html)and[ lots documentation](../../inventory/product_management/product_tracking/lots.html)to learn how to start using this feature.

### GS1-compatible QR codes[](#gs1-compatible-qr-codes)

[GS1](../operations/gs1_nomenclature.html)nomenclature can be used for serial numbers and lots.

To enable GS1 barcodes for lots and serial numbers, go to Inventory app ‣ Configuration ‣ Settings and in the Traceability section under Lots & Serial Numbers, tick the box for Print GS1 Barcodes for Lots & Serial Numbers.

Warning

 GS1 lot and serial number barcodes require a 2D-capable scanner to be scanned. See[ hardware configuration](hardware.html)to ensure that the feature is compatible with available equipment.

### Mandatory and optional scanning[](#mandatory-and-optional-scanning)

Operation types, like receipts and delivery orders,[can be configured individually](../../inventory/product_management/product_tracking/serial_numbers.html#inventory-product-management-operation-type-setting)to determine whether they require a serial or lot number to process the operation. Additionally, the* Barcode* tab of each operation type configures whether scanning the lot or serial number is mandatory.*Mandatory scan* specifies that the only way to input a required serial number or lot number is by scanning a barcode, while* optional scan* allows users to manually type in a barcode if necessary.

To make it mandatory to scan a barcode for serial numbers and lots, go to Inventory app ‣ Configuration ‣ Operations Types and select the operation type where barcodes should be required for serial numbers. Then, click the Barcode App tab, and in the MANDATORY SCAN section set Lot/Serial to Mandatory Scan.

## Barcodes for products and lots[](#barcodes-for-products-and-lots)

To print a barcode for one or multiple product lot and serial numbers, go to Inventory app ‣ Products ‣ Lots / Serial Numbers. In the list view, tick the checkbox for each the product to print, click the** Print button, and select either PDF or ZPL depending on printer setup.

## Operations[](#operations)

For any product that is tracked by lot or serial number, performing an operation with barcode can be from the main** Barcode** page by tapping Operations and tapping the desired operation in the interface or scanning the barcode for specific picking order. Once the order is scanned, select the product by tapping or scanning a barcode and scan the lot or serial number for each quantity.

Tip

 Because vendor lot and serial number barcodes could be damaged in transit and arrive in a state that cannot be scanned, it is a good practice to[ set serial number or lot scanning to optional](#inventory-barcode-mandatory-scan). Otherwise, a broken barcode would block validation of the receipt.

For products that are starting out without a serial number, there are three options to manage them: manually typing in the number, generating them ahead of time, or disabling serial numbers for that operation.

### Manually input serial and lot numbers[](#manually-input-serial-and-lot-numbers)

For instances where there are few products or rare shipments, it may be easiest to type lot or serial numbers in at the time of receipt. After opening an existing receipt or creating a new one and scanning the product bar code, tap the**(pencil)icon. Tap the Serial/Lot Number field and enter the serial number and tap Confirm.

### Generate serial numbers before a receipt[](#generate-serial-numbers-before-a-receipt)

Lot and serial numbers can be generated from a scheduled receipt before the products arrive. This has the advantage of making it possible to print all the serial numbers with the picking order for the receipt.

To generate lot and serial numbers, in the** Inventory** app click Receipts and select the receipt that requires generated lot or serial numbers. In the Operations tab, find the line for the product, and click the**(list)icon. In the Open: Stock move pop-up menu, click Generate Serials/Lots.

See also

[ Assign serial numbers](../../inventory/product_management/product_tracking/serial_numbers.html#inventory-product-management-assign-sn)

### Disable lot and serial numbers for a receipt[](#disable-lot-and-serial-numbers-for-a-receipt)

With lot and serial numbers disabled for an operation, products that are tracked by these methods can be received without supplying a serial number or lot number. It is still possible to scan a serial number at the receipt stage, but the missing numbers will need to be[ created in the Inventory app](../../inventory/product_management/product_tracking/serial_numbers.html#inventory-product-management-already-in-stock).

To disable the use of serial numbers for a particular operation type, go to Inventory app ‣ Configuration ‣ Operations Types and select the operation type. In the LOTS/SERIAL NUMBERS section, untick Create New and Use Existing ones.

Note

 The* Create New* option will require the user to supply a serial number or lot number, either by scanning or type (if[ optional scan](#inventory-barcode-mandatory-scan)is enabled), and will not[ automatically generate serial numbers](../../inventory/product_management/product_tracking/serial_numbers.html#inventory-product-management-generate-serials)the way the** Inventory** app can.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/barcode/setup/serial_numbers_lots.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](operation_types.html)|
- [previous](barcodelookup.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Barcode](../../barcode.html)»
- [Setup](../setup.html)»
- [Barcodes for lot and serial numbers]()