> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/barcode/setup/rfid.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/barcode/setup/rfid.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/barcode/setup/rfid.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/barcode/setup/rfid.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/barcode/setup/rfid.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/barcode/setup/rfid.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/barcode/setup/rfid.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/barcode/setup/rfid.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/barcode/setup/rfid.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/barcode/setup/rfid.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/barcode/setup/rfid.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/barcode/setup/rfid.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/barcode/setup/rfid.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/barcode/setup/rfid.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/barcode/setup/rfid.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/barcode/setup/rfid.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/barcode/setup/rfid.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/barcode/setup/rfid.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/barcode/setup/rfid.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/barcode/setup/rfid.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/barcode/setup/rfid.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../operations.html)|
- [previous](operation_types.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Barcode](../../barcode.html)»
- [Setup](../setup.html)»
- [RFID]()

# RFID[](#rfid)

RFID stands for Radio Frequency Identification. RFID enables the tracking of items using radio waves: RFID tags are attached to products in inventory, and RFID readers can read those tags to transmit information to a computer. RFID helps automate processes by keeping inventory accurate and tracking internal and external moves.

RFID tags transmit electronic product codes (EPC), which are unique identifiers to distinguish individual items. The EPC in Odoo is based on GS1 standards to consistently identify products worldwide. GS1 nomenclature establishes common rules for encoding information within a barcode to facilitate the global exchange of goods.

See also

[ GS1 barcode nomenclature](../operations/gs1_nomenclature.html)

## Hardware[](#hardware)

The following are required to begin working with RFID in Odoo:

- 

Zebra TCX Series mobile computer, or

- 

 Android Smartphone

 Paired with:

- 

Zebra RFD40 (can read and write RFID tags)

## Configuration[](#configuration)

Before using RFID tags to manage inventory, the Android Package Kit (APK) with RFID support must be installed on the mobile computer or smartphone.

Important

 Before installing the APK on an individual device, first enable the ability to install unknown apps in the device settings. Find this setting in the device’s App or App & Notification settings, under the Special access or Special app access section.

Then, download the APK. On the Downloads page, under the Mobile Application section, click Download next to the Android option, then select Download APK (with Zebra RFID support)from the drop-down menu. Download this file via a computer and transfer the APK via USB or Bluetooth, or use the device’s web browser to download the APK.

Install the APK. If Install unknown apps is enabled for the device’s web browser, install the APK directly from the browser download notification. If Install unknown apps is enabled for the device’s file manager, open it and navigate to the location where the file is stored, then tap it to install the APK.

Then, when reading or writing RFID tags, ensure that the Zebra device and the smart device are paired and connected.

## Set a compatible barcode[](#set-a-compatible-barcode)

Before you can manage inventory using RFID tags, a compatible barcode must be assigned to the products. Set the product barcode in the product form.

See also

[ Set product barcodes](software.html#inventory-barcode-set-barcodes)

To work with RFID, the product barcode must be GTIN-14-compatible, and inventory tracking must be enabled for the product. Product barcodes that are not GTIN-14-compatible must be upgraded to work with RFID.

Note

 Tracking by serial number or lots does not need to be enabled for this feature to work properly.

## Limitations[](#limitations)

- 

The serial number that is part of the EPC must only be numeric, as SGTIN-96 is the only supported encoding scheme for RFID tags in Odoo. Alphanumeric serial numbers are** not** supported.

- 

For products tracked by lot, the lot can be scanned in, but it will be considered as one lot with a quantity of` 1`. It does not count individual products in a receipt.

- 

Only ultra-high frequency (UHF) RFID tags are supported.

- 

Products need to be GS1-registered because barcodes must be unique.

See also

- 

[ Manage inventory with RFID](../operations/scan_rfid.html)

- 

[Retrieve EPC codes](../operations/retrieve_epcs.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/barcode/setup/rfid.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../operations.html)|
- [previous](operation_types.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Barcode](../../barcode.html)»
- [Setup](../setup.html)»
- [RFID]()