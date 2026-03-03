> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/barcode/setup/software.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/barcode/setup/software.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/barcode/setup/software.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/barcode/setup/software.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/barcode/setup/software.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/barcode/setup/software.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/barcode/setup/software.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/barcode/setup/software.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/barcode/setup/software.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/barcode/setup/software.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/barcode/setup/software.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/barcode/setup/software.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/barcode/setup/software.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/barcode/setup/software.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/barcode/setup/software.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/barcode/setup/software.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/barcode/setup/software.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/barcode/setup/software.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/barcode/setup/software.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/barcode/setup/software.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/barcode/setup/software.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](barcodelookup.html)|
- [previous](hardware.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Barcode](../../barcode.html)»
- [Setup](../setup.html)»
- [Product and location barcodes]()

# Product and location barcodes[](#product-and-location-barcodes)

Inventory operations like product configuration can be streamlined by taking advantage of barcode scanning features. Assigning barcodes to products and locations is a key step in using the** Barcode** app, and users can conveniently populate fields with a barcode scanner. This reduces manual entry, minimizes errors, and speeds up common tasks like product selection, location assignment, and inventory adjustments.

## Configuration[](#configuration)

### Barcode nomenclature[](#barcode-nomenclature)

Most retail products use EAN-13 barcodes, also known as Global Trade Identification Numbers (GTIN). To create a new GTIN for a product, a company must have a GS1 Company Prefix. See[ GS1 nomenclature](../operations/gs1_nomenclature.html)for more information about using this system.

Odoo supports using any string as a barcode, so users can also create custom internal references to use with barcode scanners. See[ Default nomenclature](../operations/barcode_nomenclature.html)to learn about optional conventions around barcodes and default values in Odoo

 To change the barcode nomenclature, go to Inventory app ‣ Configuration ‣ Settings and scroll down to the Barcode section to select the nomenclature under Barcode Scanner.

### Barcode lookup[](#barcode-lookup)

Odoo can automatically add product information using the Stock Barcode Database setting for any UPC,EAN, or ISBN barcode.

To enable automatic barcode look up, go to Inventory app ‣ Configuration ‣ Settings and scroll down to the Barcode section to tick the box for Stock Barcode Database.

See also

[ Barcode Lookup](barcodelookup.html)

## Set product barcodes[](#set-product-barcodes)

Barcodes can be assigned to existing products from the* Product Barcodes* configuration page or from any product form in the** Inventory**,**Manufacturing** or** Purchase** apps. The barcode field can be populated either by typing or using scanner input.

When adding a new product, the[ barcode lookup feature](#barcode-setup-barcodelookup)can be used to automatically find information about a product based on its barcode, and new products can be added to the database directly from the** Barcode** app by scanning a barcode.

### From Barcode app[](#from-barcode-app)

New products definitions can be added to the database product lists as well as having their on-hand inventory tracked from the** Barcode** app, if the[ Barcode Lookup feature](#barcode-setup-barcodelookup)is enabled. To create a new receipt for scanning new products, choose one of two methods:

- 

From the** Barcode** front page, tap Operations, tap Receipts, and then tap the New button.

- 

Scan a printed Receipts (WHIN)inventory command barcode.

Scanning a product that is not currently in inventory prompts a message that the product does not exist, with a button option to Create New Product. Pressing this button will search the[ Barcode Lookup](https://www.barcodelookup.com/)database for a product matching the code and format, create a new product definition in the Odoo database with the available information, and add that product to the receipt to track the quantity on hand in inventory.

Note

 Even if a transfer order with a product created through** Barcode** is cancelled, the product remains available in the products list in the** Inventory** app unless it is deleted.

### From a product form[](#from-a-product-form)

Barcodes can be added to both existing products and new products as they are created through the products configuration form. To access a product’s form, go to Inventory app ‣ Products ‣ Products and select the product to add a barcode to.

In the General Information tab, click the Barcode field to either type in the barcode or use a scanner to input the barcode value.

Note

 If using[ product variants](../../../sales/sales/products_prices/products/variants.html), configure barcodes on individual variants and not the product template to allow scanning to retrieve the variants.

### From Inventory settings[](#from-inventory-settings)

To access the* Product Barcodes* configuration page, go to Inventory app ‣ Configuration ‣ Settings. In the Barcode section, under the Barcode Scanner feature, click** Configure Product Barcodes. From this list view, click the Barcodes column for any product to enter its barcode. Barcode scanners will populate this field when the product is scanned.

Tip

 To filter for the products that do not have barcodes yet, click the**(Toggle Search Panel)icon to add a custom filter where the Barcode property is is not set.

## Print location barcodes[](#print-location-barcodes)

Barcodes can be assigned to locations to track of where products are stored and manage transfers, and are automatically available if the[ Storage Locations](../../inventory/warehouses_storage/inventory_management/use_locations.html)feature is enabled.

To print barcodes for locations, go to Inventory app ‣ Configuration ‣ Settings, scroll down to the Warehouse section and click** Locations. Tick the boxes for locations and the Print button will appear, downloading a PDF with barcodes for all selected locations.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/barcode/setup/software.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](barcodelookup.html)|
- [previous](hardware.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Barcode](../../barcode.html)»
- [Setup](../setup.html)»
- [Product and location barcodes]()