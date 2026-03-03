> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/purchase/manage_deals/purchase_templates.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/purchase/manage_deals/purchase_templates.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/purchase/manage_deals/purchase_templates.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/purchase/manage_deals/purchase_templates.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/purchase/manage_deals/purchase_templates.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/purchase/manage_deals/purchase_templates.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/purchase/manage_deals/purchase_templates.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/purchase/manage_deals/purchase_templates.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/purchase/manage_deals/purchase_templates.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/purchase/manage_deals/purchase_templates.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/purchase/manage_deals/purchase_templates.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/purchase/manage_deals/purchase_templates.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/purchase/manage_deals/purchase_templates.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/purchase/manage_deals/purchase_templates.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/purchase/manage_deals/purchase_templates.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/purchase/manage_deals/purchase_templates.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/purchase/manage_deals/purchase_templates.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/purchase/manage_deals/purchase_templates.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/purchase/manage_deals/purchase_templates.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/purchase/manage_deals/purchase_templates.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/purchase/manage_deals/purchase_templates.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](control_bills.html)|
- [previous](calls_for_tenders.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Purchase](../../purchase.html)»
- [Manage deals](../manage_deals.html)»
- [Purchase templates]()

# Purchase templates[](#purchase-templates)

*Purchase templates* are an agreement type that allow for the repeated creation of requests for quotations (RFQs) for recurring purchases. Products can then be added and quantities can be changed, as needed. Purchase templates can be used for multiple vendors, saving time and simplifying the RFQ process.

Purchase templates differ from* blanket orders* in that a[ blanket order](blanket_orders.html)is a large order split into several deliveries, therefore all RFQs must be for the same vendor. Purchase templates can be replicated for multiple vendors, and can copy over quantities, which is useful when placing frequent orders.

## Configuration[](#configuration)

First, navigate to Purchase app ‣ Configuration ‣ Settings. Under the Orders section, tick the Purchase Agreements checkbox. Click Save to save the changes.

## Create a new template[](#create-a-new-template)

Navigate Purchase app ‣ Orders ‣ Purchase Agreements and click New.

Select a Vendor from the drop-down list.

Tip

 To make this template available to use with multiple vendors, leave the Vendor field blank.

In the Agreement Type field, select Purchase Template from the drop-down.

Confirm the information in the remaining fields is correct, or update as needed.

On the Products tab, click Add a line, and select the desired product. Update the Quantity, and set the Unit Price.

Important

 When adding products to a new blanket order, the pre-existing prices of products are not automatically added to the product lines. Instead, the prices** must** be manually assigned, by changing the value in the Unit Price column to an agreed-upon price with the listed vendor. Otherwise, the price will remain` 0`.

After adding all necessary products, click Confirm.

### Create a new RFQ from a purchase template[](#create-a-new-rfq-from-a-purchase-template)

After confirming a purchase template, new quotations can be created directly from the purchase template form.RFQs using this form are pre-populated with information based on the rules set in the form. Additionally, new quotations are automatically linked to this purchase template form, via the** RFQs/Orders smart button at the top of the form.

To[ create a new quotation](rfq.html#purchase-manage-deals-create-new-rfq), click New Quotation. This opens a new RFQ, that is pre-populated with the correct information, depending on the settings configured on the purchase template form.

If there was no vendor identified on the purchase template, choose a Vendor from the drop-down list. Products can be added to the RFQ by clicking Add a product in the Products tab. To remove a product, click the**(trash)icon at the far-right of the product line.

From the new RFQ form, click Send by Email to compose and send an email to the listed vendor. Click Print RFQ to generate a printable PDF of the quotation; or, once ready, click Confirm Order to confirm the purchase order.

After confirming the order, return to the purchase template via the breadcrumbs. The** RFQs/Orders smart button has been updated to list the confirmed order.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/purchase/manage_deals/purchase_templates.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](control_bills.html)|
- [previous](calls_for_tenders.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Purchase](../../purchase.html)»
- [Manage deals](../manage_deals.html)»
- [Purchase templates]()