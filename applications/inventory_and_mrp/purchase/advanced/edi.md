> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/purchase/advanced/edi.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/purchase/advanced/edi.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/purchase/advanced/edi.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/purchase/advanced/edi.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/purchase/advanced/edi.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/purchase/advanced/edi.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/purchase/advanced/edi.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/purchase/advanced/edi.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/purchase/advanced/edi.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/purchase/advanced/edi.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/purchase/advanced/edi.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/purchase/advanced/edi.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/purchase/advanced/edi.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/purchase/advanced/edi.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/purchase/advanced/edi.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/purchase/advanced/edi.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/purchase/advanced/edi.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/purchase/advanced/edi.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/purchase/advanced/edi.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/purchase/advanced/edi.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/purchase/advanced/edi.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](purchase_dashboard.html)|
- [previous](procurement_expenses_report.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Purchase](../../purchase.html)»
- [Advanced](../advanced.html)»
- [EDI purchase-to-sales order import]()

# EDI purchase-to-sales order import[](#edi-purchase-to-sales-order-import)

Electronic data interchange (EDI) enables companies using different software systems to exchange information in a standardized, structured format.

In Odoo, a* purchase order*(PO) can be exported as an XML file and imported as a* sales order*(SO) into another Odoo database, removing the need for manual entry of products, quantities, prices, and other key information.

The workflow in this document describes how buyers and sellers exchange data directly between their Odoo databases. As an alternative, sellers can receive a PDF version of the request for quotation (RFQ) by email and[ upload it directly in their Sales dashboard](#purchase-advanced-rfq-upload).**This method is simpler** but does not use the XML-based exchange described in the document.

Note

 Exported XMLs follow the[ UBL schema](https://docs.peppol.eu/poacc/upgrade-3/syntax/Order/tree/). When exchanging data between two Odoo databases, this schema remains compatible.

However, implementing custom developments for software that does not support the UBL schema may introduce additional complexity.

## Roles and configuration[](#roles-and-configuration)

To facilitate the EDI workflow, two companies are involved: the buyer (the company placing the order) and the seller (the company fulfilling the order). Each company has specific roles and configurations.

### Buyer database[](#buyer-database)

The buyer database is responsible for creating and confirming purchase orders. Prerequisites include:

- 

(required)[installing](../../../general/apps_modules.html#general-install)the** Purchase** app

- 

(optional) adding vendors (the sellers in this workflow) as[ portal users](../../../general/users/user_portals.html).

### Seller database[](#seller-database)

The seller database is responsible for receiving and processing sales orders. The only prerequisite is[ installing](../../../general/apps_modules.html#general-install)the** Sales** app.

## Workflow[](#workflow)

### Buyer’s process[](#buyer-s-process)

To begin, the buyer (in their database) navigates to the Purchase app to create a RFQ.

Set the Vendor to the portal user representing the seller, and Confirm the RFQ. Doing so converts it into a[ purchase order](../manage_deals/rfq.html).

Example

 PO from the buyer’s database. The Vendor is the seller’s portal user account, Joel.

### Seller’s process[](#seller-s-process)

Once the PO is confirmed, it appears on the seller’s portal dashboard. The seller downloads the XML file and uploads it to their database.

#### Download file[](#download-file)

As the seller, log in to the buyer’s database as the portal user. On the dashboard, scroll down and click the Our Orders button. Doing so reveals a list of purchase orders the buyer’s database has addressed to the portal user.

Select the desired purchase order, and the click Connect with your software!button.

In the pop-up window, copy the provided URL, and paste it into a new browser tab to download the XML file.

Example

 Joel’s portal view of the PO. The first image displays the Connect with your software!button, and the second image displays a pop-up window with the Copy button.

Example

[` XML file`](../../../../_downloads/393c486cef31f33453cb187b71fbac3a/P00017.xml)for PO00017

####  Upload file[](#upload-file)

Next, the seller logs in to their own Odoo database and opens Sales app. Click Upload and select the downloaded XML file. Alternatively, users can drag and drop the file into the Quotations dashboard.

Doing so automatically generates a sales order with the customer populated as the buyer and all product lines, quantities, and prices pre-filled. This process ensures efficient and accurate data exchange between the two databases.

Uploaded SO in the seller’s database.[](#id1)

See also

[ Create quotations](../../../sales/sales/sales_quotations/create_quotations.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/purchase/advanced/edi.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](purchase_dashboard.html)|
- [previous](procurement_expenses_report.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Purchase](../../purchase.html)»
- [Advanced](../advanced.html)»
- [EDI purchase-to-sales order import]()