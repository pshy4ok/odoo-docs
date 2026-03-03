> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/purchase/products/temporary_reordering.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/purchase/products/temporary_reordering.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/purchase/products/temporary_reordering.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/purchase/products/temporary_reordering.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/purchase/products/temporary_reordering.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/purchase/products/temporary_reordering.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/purchase/products/temporary_reordering.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/purchase/products/temporary_reordering.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/purchase/products/temporary_reordering.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/purchase/products/temporary_reordering.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/purchase/products/temporary_reordering.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/purchase/products/temporary_reordering.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/purchase/products/temporary_reordering.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/purchase/products/temporary_reordering.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/purchase/products/temporary_reordering.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/purchase/products/temporary_reordering.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/purchase/products/temporary_reordering.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/purchase/products/temporary_reordering.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/purchase/products/temporary_reordering.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/purchase/products/temporary_reordering.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/purchase/products/temporary_reordering.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../manage_deals.html)|
- [previous](reordering.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Purchase](../../purchase.html)»
- [Products](../products.html)»
- [Temporary reordering rules]()

# Temporary reordering rules[](#temporary-reordering-rules)

Some businesses require certain products to always have a minimum quantity of stock on-hand at any given time. To avoid stock falling below a certain threshold, companies can create* reordering rules* in Odoo to automate purchase orders for specific products.

Reordering rules keep the forecasted stock levels above a certain threshold, without exceeding a specified upper limit, or maximum amount. When a product with a reordering rule falls below a specified quantity, Odoo generates an order using the specified* route*(e.g.*Buy* or* Manufacture*) to replenish the stock.

In certain cases, businesses might opt for* temporary reordering rules* when they do not want specific products to be replenished automatically.

In Odoo, a “temporary” reordering rule is created in the replenishment dashboard when a product:

- 

is configured with a* Buy* route

- 

 has no reordering rule configured

- 

 has` 0` quantity in stock

- 

 is included in a sales order (SO).

This rule is deleted upon confirmation of the purchase order (PO) generated for the product.

See also

- 

[ Reordering rules](../../inventory/warehouses_storage/replenishment/reordering_rules.html)

- 

[Configure reordering rules](reordering.html)

## Configuration[](#configuration)

To configure a product that triggers temporary reordering rules when its stock reaches` 0`, begin by going to Inventory app ‣ Products ‣ Products, and click New.

Note

 The same configurations can also be made on an existing product, by going to Inventory app ‣ Products ‣ Products, and selecting an existing product.

On the product form, enter the product name, and ensure the Can be Sold and Can be Purchased options are enabled, located beneath the Product Name field.

Then, set the Product Type to` Storable Product`, under the General Information tab.

Next, click the Purchase tab, and under Vendor, click Add a line to select a vendor from the drop-down menu. Then, set a purchase price under Price.

Important

 A vendor** must** be set for temporary reordering rules to work. While a PO can still be created automatically, attempting to replenish the product from the Replenishment dashboard in the* Inventory* app triggers a warning to add a vendor on the product form.

Before creating a SO for the product, ensure the On Hand smart button on the product form reads` 0.00 Units`. Then, ensure that the Reordering Rules smart button reads` 0`, indicating there are no rules applied to this product.

## Trigger temporary reordering rule[](#trigger-temporary-reordering-rule)

To trigger a temporary reordering rule, create a new sales order for a product by navigating to Sales app ‣ New.

Then, add a customer in the Customer field, and click Add a product under the Product column in the Order Lines tab. Next, select the desired product from the drop-down menu. Lastly,Confirm the SO.

## Check replenishment report[](#check-replenishment-report)

To see the temporary reordering rule created for the out-of-stock product included in the sales order, navigate to Inventory app ‣ Operations ‣ Replenishment. Doing so opens the Replenishment dashboard.

On this dashboard, locate the product for which the temporary reordering rule was created. On its product line, its On Hand quantity, negative Forecast quantity,*Buy* Route, and To Order quantity to replenish can be seen.

Additionally, two replenishment options are located to the far-right of the row:Order Once and Automate.

To use the one-time, temporary reordering rule, click Order Once. This action triggers a confirmation pop-up window in the top-right corner, reading The following replenishment order has been generated, along with a new purchase order number.

Tip

 Once the purchase order has been generated after clicking Order Once, refresh the page. The temporary reordering rule for the product no longer appears in the Replenishment dashboard.

## Complete purchase order[](#complete-purchase-order)

To view the purchase order created from the Replenishment dashboard, navigate to the Purchase app, and select the generated PO from the Requests for Quotation overview.

From here, click Confirm Order, then click Receive Products. Finally, click Validate to complete the purchase order.

Now, the original sales order can be delivered and invoiced.

Note

 Once the SO is delivered and invoiced, ensure there are no reordering rules on the product form.

Go to Inventory app ‣ Products ‣ Products, select the product, and confirm that the Reordering Rules smart button displays` 0`.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/purchase/products/temporary_reordering.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../manage_deals.html)|
- [previous](reordering.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Purchase](../../purchase.html)»
- [Products](../products.html)»
- [Temporary reordering rules]()