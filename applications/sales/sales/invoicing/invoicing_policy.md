> Source: https://www.odoo.com/documentation/19.0/applications/sales/sales/invoicing/invoicing_policy.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/sales/invoicing/invoicing_policy.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/sales/invoicing/invoicing_policy.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/sales/invoicing/invoicing_policy.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/sales/invoicing/invoicing_policy.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/sales/invoicing/invoicing_policy.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/sales/invoicing/invoicing_policy.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/sales/invoicing/invoicing_policy.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/sales/invoicing/invoicing_policy.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/sales/invoicing/invoicing_policy.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/sales/invoicing/invoicing_policy.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/sales/invoicing/invoicing_policy.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/sales/invoicing/invoicing_policy.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/sales/invoicing/invoicing_policy.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/sales/invoicing/invoicing_policy.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/sales/invoicing/invoicing_policy.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/sales/invoicing/invoicing_policy.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/sales/invoicing/invoicing_policy.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/sales/invoicing/invoicing_policy.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/sales/invoicing/invoicing_policy.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/sales/invoicing/invoicing_policy.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](down_payment.html)|
- [previous](../invoicing.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Sales](../../sales.html)»
- [Invoicing Method](../invoicing.html)»
- [Invoicing policies]()

# Invoicing policies[](#invoicing-policies)

Depending on business needs, it may be advantageous to choose whether to invoice customers based on the goods and services that they order or when those goods and services are delivered to them. To allow businesses maximum flexibility to best meet their needs, Odoo offers two invoicing policies that can be enabled in the** Sales** app:[Invoice what is ordered](#invoice-on-order)and[ Invoice what is delivered](#invoice-on-delivery).

- 

The* Invoice what is ordered* rule is used as the default mode in Odoo** Sales**, which means customers are invoiced once the sales order is confirmed.

- 

The* Invoice what is delivered* rule invoices customers once the delivery is done. This rule is often used for businesses that sell materials, liquids, or food in large quantities. In these cases, the ordered quantity may differ slightly from the delivered quantity, making it preferable to invoice the quantity actually delivered. When the delivery order is validated, Odoo will automatically decrease the on-hand quantity in the inventory.

To configure an invoicing policy, go to Sales app ‣ Configuration ‣ Settings, and under the Invoicing heading, select an Invoicing Policy option:Invoice what is ordered or Invoice what is delivered.

Activating an invoicing policy option automatically applies the chosen option to all newly created products. Existing products** must** have their invoicing policy manually updated on their product forms.

Important

 If the Invoice what is delivered option is chosen, it is** not** possible to activate the Automatic Invoice feature, which automatically generates invoices when an online payment is confirmed. Regular draft invoices can only be created once the delivery order has been processed and validated.

## Changing the invoicing policy for existing products[](#changing-the-invoicing-policy-for-existing-products)

After the invoicing policy has been configured in* Settings*, navigate to a product’s form through Sales app ‣ Products ‣ Products and choosing a product. Locate the Invoicing Policy option located under the General Information tab. Use the drop-down menu to change the policy.

### Invoicing what is ordered[](#invoicing-what-is-ordered)

The* Invoice what is ordered* option is used as the default mode in the** Sales** app, which means customers are invoiced once a quotation has been sent to the customer and confirmed. The creation of a quotation in turn leads to the creation and confirmation of a sales order. An invoice can then be created as soon as the sales order is confirmed.

This invoicing policy has no impact on the basic Odoo sales flow.

## Invoice ordered quantity workflow[](#invoice-ordered-quantity-workflow)

Confirm that the product’s invoicing policy is set to Ordered quantities in the product form.[Create a quotation and sales order](../sales_quotations/create_quotations.html#sales-create-quotation)as normal. After the sales order has been confirmed, create an invoice by clicking the Create Invoice button on the sales order form. Choose the type of invoice to be sent, click Create Draft Invoice, confirm the invoice when ready, and proceed with the payment flow as normal.

Example

 A independent artisan with a small business sells handmade jewelery nationwide online. Because they have direct control over their inventory levels and ship with 3rd party carriers, they invoice their customers after a sales order has been confirmed.

The artisan receives an order for a necklace. They send their customer a quotation, confirm it, and create a sales order. After the sales order has been confirmed, an invoice can be created and sent to the customer for payment without any additional steps be taken. The invoice gets paid, the necklace is shipped and delivered, and the transaction is complete.

### Invoicing what is delivered[](#invoicing-what-is-delivered)

The* Invoice what is delivered* option invoices customers as different amounts of the ordered goods are delivered. This option is often used for businesses that sell large quantities of physical goods in each sales order, but may not always be able to completely fulfill a given order all at once. In these cases, the ordered quantity may differ slightly from the delivered quantity based on product availability. Once a quotation is confirmed, and the status changes from Quotation sent to Sales order, Odoo automatically adds both the delivered and invoiced quantities to the invoice and sales order. Both partial and complete deliveries are tracked.[Backorders](../../../inventory_and_mrp/inventory/shipping_receiving/setup_configuration/multipack.html#inventory-shipping-backorders)can be created for partial orders that will be completed at a later time.

This invoicing policy has a minor impact on the sales flow because the delivered quantity of a product needs to be manually entered on the sales order.

## Invoice delivered quantity workflow[](#invoice-delivered-quantity-workflow)

Confirm that the product’s invoicing policy is set to Delivered quantities in the product form.[Create a quotation and sales order](../sales_quotations/create_quotations.html#sales-create-quotation)as normal. After the sales order has been confirmed, the product must be delivered before an invoice can be created.

Once the product has been shipped and delivery has been confirmed, click the Delivery smart button on the sales order screen and click Validate to validate the delivery order. Once at least a partial delivery has been confirmed, return to the sales order form. The Create Invoice button is now purple to indicate that an invoice can be created and confirmed, and that it is possible to proceed with the payment flow as normal.

Warning

 If a user attempts to create an invoice without validating the delivered quantity, the system returns an error message alerting them to the issue.

Example

 A produce distributor using the invoice what is delivered option sells 50 heads of lettuce to a local restaurant. At the time the delivery is made, only 40 heads are available. The distributor delivers the available heads of lettuce and creates an invoice for what was delivered. Later, when more supply comes in, the distributor delivers the remaning 10 heads of lettuce and creates a second invoice to complete the order.

See also

- 

[ Create quotations](../sales_quotations/create_quotations.html)

- 

[Down payments](down_payment.html)

- 

[Inventory](../../../inventory_and_mrp/inventory.html)

- 

[Multi-package shipments](../../../inventory_and_mrp/inventory/shipping_receiving/setup_configuration/multipack.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/sales/invoicing/invoicing_policy.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](down_payment.html)|
- [previous](../invoicing.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Sales](../../sales.html)»
- [Invoicing Method](../invoicing.html)»
- [Invoicing policies]()