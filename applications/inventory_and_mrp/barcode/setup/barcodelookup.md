> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/barcode/setup/barcodelookup.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/barcode/setup/barcodelookup.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/barcode/setup/barcodelookup.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/barcode/setup/barcodelookup.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/barcode/setup/barcodelookup.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/barcode/setup/barcodelookup.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/barcode/setup/barcodelookup.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/barcode/setup/barcodelookup.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/barcode/setup/barcodelookup.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/barcode/setup/barcodelookup.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/barcode/setup/barcodelookup.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/barcode/setup/barcodelookup.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/barcode/setup/barcodelookup.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/barcode/setup/barcodelookup.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/barcode/setup/barcodelookup.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/barcode/setup/barcodelookup.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/barcode/setup/barcodelookup.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/barcode/setup/barcodelookup.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/barcode/setup/barcodelookup.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/barcode/setup/barcodelookup.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/barcode/setup/barcodelookup.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](serial_numbers_lots.html)|
- [previous](software.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Barcode](../../barcode.html)»
- [Setup](../setup.html)»
- [Barcode Lookup]()

# Barcode Lookup[](#barcode-lookup)

[Barcode Lookup](https://www.barcodelookup.com/)allows you to scan (or enter) products’ barcodes (UPC,EAN, or ISBN) to automatically create them in your Odoo database, complete with product names, descriptions, images, categories, etc.

## Configuration[](#configuration)

If your database is hosted on** Odoo Online**, you can use Barcode Lookup without configuration.

If your database is hosted on** Odoo.sh** or** on-premise**, proceed as follows:

- 

Visit the[ Barcode Lookup website](https://www.barcodelookup.com/api)and click Sign Up for the API.

- 

Choose the appropriate plan based on the number of barcodes you need to scan.

- 

Fill in the required details and complete the registration process.

- 

Copy the API key.

- 

In Odoo, open the Settings app, scroll down to the Integrations section, and, under Barcode Database, paste the Barcode Lookup API Key.

## Use[](#use)

To fill in product information using Barcode Lookup, create a new product and fill in the Barcode field. The product’s details are then automatically imported from Barcode Lookup, updating the following fields:Name,Price,Description,Tax,Image,Weight,Attributes,Product category, and Volume. You can then modify any field(s) as needed.

See also

[ Create new products during internal transfers using the Barcode Lookup database](software.html#barcode-setup-barcodelookup).
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/barcode/setup/barcodelookup.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](serial_numbers_lots.html)|
- [previous](software.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Barcode](../../barcode.html)»
- [Setup](../setup.html)»
- [Barcode Lookup]()