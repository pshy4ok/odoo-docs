> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/barcode/operations/retrieve_epcs.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/barcode/operations/retrieve_epcs.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/barcode/operations/retrieve_epcs.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/barcode/operations/retrieve_epcs.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/barcode/operations/retrieve_epcs.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/barcode/operations/retrieve_epcs.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/barcode/operations/retrieve_epcs.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/barcode/operations/retrieve_epcs.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/barcode/operations/retrieve_epcs.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/barcode/operations/retrieve_epcs.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/barcode/operations/retrieve_epcs.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/barcode/operations/retrieve_epcs.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/barcode/operations/retrieve_epcs.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/barcode/operations/retrieve_epcs.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/barcode/operations/retrieve_epcs.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/barcode/operations/retrieve_epcs.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/barcode/operations/retrieve_epcs.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/barcode/operations/retrieve_epcs.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/barcode/operations/retrieve_epcs.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/barcode/operations/retrieve_epcs.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/barcode/operations/retrieve_epcs.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../../quality.html)|
- [previous](scan_rfid.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Barcode](../../barcode.html)»
- [Daily operations](../operations.html)»
- [Retrieve EPC codes]()

# Retrieve EPC codes[](#retrieve-epc-codes)

Electronic product codes (EPC) are globally unique identifiers assigned to specific products, allowing items to be distinguished at the individual level. These identifiers support accurate inventory management by enabling faster cycle counts, streamlined adjustments, and more precise stock control.

After EPCs are[ obtained](#barcode-operations-retrieve-epcs-gs1)from GS1, they are[ encoded](#barcode-operations-write-epcs)onto RFID tags, which are then applied to products and used throughout the inventory process.

See also

 Set up[ RFID](../setup/rfid.html)

## Retrieving EPCs from GS1[](#retrieving-epcs-from-gs1)

To retrieve an EPC to encode on a tag, use[ GS1’s EPC Encoder/Decoder tool](https://www.gs1.org/services/epc-encoderdecoder).

- 

Enter the GTIN-14 barcode of the product in the application identifier(01)field.

- 

Enter the product’s serial number in the(21)field.

- 

Specify a company prefix length.

- 

Specify the size of the tag and its filter value.

## Generating EPCs in Odoo[](#generating-epcs-in-odoo)

Generate EPCs for tracked products directly in Odoo. Products should be tracked by serial number, but this is not a requirement. A GTIN-14-compatible barcode must be set on the product.

To retrieve the EPCs for a receipt of products:

- 

On the receipt, click the** Detailed Operations button next to the Quantity field. The Detailed Operations box opens.

- 

From here, specify or generate serial numbers for the products. Be sure to save the serial numbers.

- 

Validate the receipt.

- 

Click the Moves smart button. Select all received items, then click the** Actions button, then select Export.

- 

On the Export Data screen, select Electronic Product Code from the list of available fields, then click Export. The file downloads to the device. All of the EPCs for the receipt are included in that file.

Note

 EPCs can be exported from any Moves list, not just receipts.

## Writing EPCs to RFID tags[](#writing-epcs-to-rfid-tags)

After retrieving the EPCs, you can use an RFID writer to write the EPCs onto RFID tags. The process to write EPCs varies by RFID writer manufacturer. Refer to the RFID writer’s documentation for more information.

See also

- 

[ GS1 barcode nomenclature](gs1_nomenclature.html)

- 

[GS1 barcode usage](gs1_usage.html)

- 

[Adjust inventory with barcodes](adjustments.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/barcode/operations/retrieve_epcs.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../../quality.html)|
- [previous](scan_rfid.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Barcode](../../barcode.html)»
- [Daily operations](../operations.html)»
- [Retrieve EPC codes]()