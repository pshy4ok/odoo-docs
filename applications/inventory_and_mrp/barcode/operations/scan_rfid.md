> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/barcode/operations/scan_rfid.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/barcode/operations/scan_rfid.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/barcode/operations/scan_rfid.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/barcode/operations/scan_rfid.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/barcode/operations/scan_rfid.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/barcode/operations/scan_rfid.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/barcode/operations/scan_rfid.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/barcode/operations/scan_rfid.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/barcode/operations/scan_rfid.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/barcode/operations/scan_rfid.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/barcode/operations/scan_rfid.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/barcode/operations/scan_rfid.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/barcode/operations/scan_rfid.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/barcode/operations/scan_rfid.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/barcode/operations/scan_rfid.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/barcode/operations/scan_rfid.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/barcode/operations/scan_rfid.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/barcode/operations/scan_rfid.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/barcode/operations/scan_rfid.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/barcode/operations/scan_rfid.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/barcode/operations/scan_rfid.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](retrieve_epcs.html)|
- [previous](gs1_usage.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Barcode](../../barcode.html)»
- [Daily operations](../operations.html)»
- [Manage inventory with RFID]()

# Manage inventory with RFID[](#manage-inventory-with-rfid)

Managing inventory with an RFID barcode scanner is possible with the** Barcodes** app and a physical RFID scanner.

See also

[ RFID](../setup/rfid.html)

Make sure the RFD40 scanner is paired and connected to the mobile computer or smartphone. Open an operation (like a receipt, transfer, delivery order, or manufacturing order), or count inventory using the RFID scanner. Scanning an existing operation barcode pulls up the relevant inventory or manufacturing documents in Odoo on the mobile device.

## Overview of the workflow[](#overview-of-the-workflow)

With the RFD40 scanner in hand, open the** Barcode** app on the computer or phone. Open the operation record (via the** Barcode** interface or scanning the operation barcode), or open the Inventory count operation. Scan the RFID barcodes for the product.

See also

[ Operation types and commands](../setup/operation_types.html)

To begin managing inventory using RFID tags, open the** Barcode** app on the smart device.

## Manage inventory[](#manage-inventory)

From the** Barcode** app, scan the operation barcode or tap the Operations button to open operations for receipts, internal transfers, delivery orders, or manufacturing orders. If the reading device is not connected, Odoo will automatically connect to the device. When the device is connected, a toast notification appears on the screen that verifies the connection. Scan the products, then validate the scan on the mobile computer or smartphone.

## Counting inventory[](#counting-inventory)

It is required by many factories and warehouses to keep track of inventory, including regular counts of products to ensure all records are correct. To change the amount of a product in stock, or adjust inventory, open the Inventory count operation. Scan the products to count. If necessary, verify the count manually. You can update the count by clicking the**(edit)icon. Click Apply to apply the count on the smart device.

See also

[ Retrieve EPC codes](retrieve_epcs.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/barcode/operations/scan_rfid.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](retrieve_epcs.html)|
- [previous](gs1_usage.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Barcode](../../barcode.html)»
- [Daily operations](../operations.html)»
- [Manage inventory with RFID]()