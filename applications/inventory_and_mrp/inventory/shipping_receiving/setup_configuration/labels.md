> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/labels.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/labels.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/labels.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/labels.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/labels.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/labels.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/labels.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/labels.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/labels.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/labels.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/labels.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/labels.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/labels.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/labels.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/labels.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/labels.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/labels.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/labels.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/labels.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/labels.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/labels.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](bpost.html)|
- [previous](third_party_shipper.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Shipping and receiving](../../shipping_receiving.html)»
- [Delivery methods](../setup_configuration.html)»
- [Print shipping labels]()

# Print shipping labels[](#print-shipping-labels)

Integrate Odoo with[ third-party shipping carriers](third_party_shipper.html)to automatically generate shipping labels that includes prices, destination addresses, tracking numbers, and barcodes.

See also

[ Automatically print shipping carrier labels](print_on_validation.html#inventory-shipping-receiving-carrier-labels)

## Configuration[](#configuration)

To generate labels for a third-party shipping carrier, first[ install the third-party shipping connector](third_party_shipper.html). Then, configure and activate the[ delivery method](third_party_shipper.html#inventory-shipping-receiving-configure-delivery-method), being sure to set the Integration Level to Get Rate and Create Shipment to generate shipping labels. Finally, provide the company’s[ source address](third_party_shipper.html#inventory-shipping-receiving-configure-source-address)and[ product weights](third_party_shipper.html#inventory-shipping-receiving-configure-weight).

See also

[ Third-party shipping carriers](third_party_shipper.html)

### Labels for multi-step[](#labels-for-multi-step)

For companies using[ two](../daily_operations/receipts_delivery_two_steps.html)or[ three step delivery](../daily_operations/delivery_three_steps.html), labels can be triggered to print after validating the picking or packing operation. To do that, go to Inventory app ‣ Configuration ‣ Operations Types, and choose the desired operation.

On the Operation Type configuration page, tick the Print Label checkbox. Enabling this feature ensures that the third-party shipping label is printed upon validating this operation.

Example

 For[ two-step delivery](../daily_operations/receipts_delivery_two_steps.html), where products are placed directly in packages during picking, companies can print shipping labels during picking instead of delivery. Odoo allows users to enable the Print Label feature on the` Pick` operation itself to achieve this flexibility.

## Print tracking labels[](#print-tracking-labels)

Tracking labels are printed when specific operations are validated. By default, validating a delivery order (DO) generates a tracking label in the chatter.

Note

 For companies using two or three step delivery, refer to the[ printing labels for multi-step delivery](#inventory-shipping-receiving-picking-config)section to learn how to print the label after validating a picking or packing operation.

When both the* Sales* and* Inventory* apps are installed, begin in the Sales app, and proceed to the desired quotation or sales order (SO). There, and[ add the shipping cost](#inventory-shipping-receiving-add-shipping-quote)to the order. Then, navigate to the linked DO— or another operation type when using multi-step delivery — to validate the operation and print the label.

If only the* Inventory* app is installed, create DOs directly in the Inventory app,[add the third-party carrier](#inventory-shipping-receiving-validate-print-label)in the Carrier field, and validate the DO.

### Add shipping on quotation[](#add-shipping-on-quotation)

To generate a tracking label for an order, begin by creating a quotation in Sales app ‣ Orders ‣ Quotations, clicking New, and filling out the quotation form. Then, click the Add Shipping button in the bottom-right corner of the quotation.

In the resulting pop-up window, select the intended carrier from the Shipping Method drop-down menu. The Total Order Weight field is automatically populated, based on the[ weight of products in the order](third_party_shipper.html#inventory-shipping-receiving-configure-weight). Modify this field to overwrite the predicted weight, and use this weight to estimate the cost of shipping.

Next, click Get Rate to display the shipping cost for the customer, via the third-party carrier in the Cost field.

Important

 If clicking Get Rate results in an error, ensure the[ warehouse’s address](third_party_shipper.html#inventory-shipping-receiving-configure-source-address)and[ weight of products in the order](third_party_shipper.html#inventory-shipping-receiving-configure-weight)are properly configured.

Click Add to add the cost to the quotation, which is listed as the[ configured delivery product](new_delivery_method.html#inventory-shipping-receiving-delivery-product). Finally, click Confirm on the quotation, and click the Delivery smart button to access the DO.

Tip

 For users who do not have the* Sales* app installed, specify the Carrier by going to the Inventory app, navigating to the DO, and going to the Additional Info tab.

### Validate delivery order[](#validate-delivery-order)

On a delivery order form, navigate to the Additional Info tab to ensure the third-party shipping carrier has been added to the Carrier field.

Important

 If the* Sales* app is not installed, the third-party carrier is set in the Carrier field.

After the items in the order have been packed, click Validate to get the shipping carrier’s tracking number, and generate the shipping label.

Note

 Create or select an existing delivery order by going to the Inventory app, and selecting the Delivery Orders card.

The Tracking Reference number is generated in the Additional Info tab of the delivery order. Click the Tracking smart button to access the tracking link from the shipping carrier’s website.

The tracking label is found in PDF format in the chatter.

Note

 For multi-package shipping, one label is generated per package. Each label appears in the chatter.

Sample label generated from Odoo’s shipping connector with FedEx.[](#id1)

See also

- 

[ Shipping cost invoicing](invoicing.html)

- 

[Multi-package shipments](multipack.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/labels.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](bpost.html)|
- [previous](third_party_shipper.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Shipping and receiving](../../shipping_receiving.html)»
- [Delivery methods](../setup_configuration.html)»
- [Print shipping labels]()