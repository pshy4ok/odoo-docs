> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/stock.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/stock.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/stock.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/stock.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/stock.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/stock.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/stock.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/stock.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/stock.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/stock.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/stock.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/stock.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/stock.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/stock.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/stock.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/stock.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/stock.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/stock.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/stock.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/stock.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/stock.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](locations.html)|
- [previous](forecast.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Warehouses and storage](../../warehouses_storage.html)»
- [Reporting](../reporting.html)»
- [Stock report]()

# Stock report[](#stock-report)

Use the stock report in Odoo* Inventory* for a detailed list of all stored products, including those reserved, purchased and in transit, as well as those delivered to customers.

Note

 The reporting feature is only accessible to users with[ admin access](../../../../general/users/access_rights.html).

To access the stock report, go to Inventory app ‣ Reporting ‣ Stock.

## Navigate the report[](#navigate-the-report)

On the stock report, the left sidebar includes several groupings to narrow down what is being shown. The default groupings are Warehouses, which filters products by specific warehouses, and Category, which shows products within a selected product category.

Note

 The Warehouse grouping is only available when there are multiple warehouses in the database. Refer to the[ Warehouses](../inventory_management/warehouses.html)documentation for more details.

In the report itself, the columns represent:

- 

Product: name of the product.

- 

Unit Cost: average inventory valuation per unit, adjusted based on the cost to purchase and/or manufacture the product.

- 

Total Value: Total inventory valuation of the product, calculated by multiplying unit cost by on-hand quantity.

See also

  - 

[ Compute average cost inventory valuation per unit](../../../../finance/accounting/get_started/avg_price_valuation.html#inventory-avg-cost-formula)

  - 

[Inventory valuation methods](../../inventory_valuation/cheat_sheet.html)

- 

On Hand: current quantity of products. Click the**(pencil)icon to[ modify the on-hand quantity](../inventory_management/count_products.html).

- 

Free to Use: on-hand quantity that are** not** reserved for delivery or manufacturing orders, and are available to sell or use.

- 

Incoming: items expected to arrive at the warehouse. Number of products is based on quantities in confirmed purchase orders.

- 

Outgoing: items expected to leave the warehouse or be consumed in manufacturing orders. Number of products is based on quantities in confirmed sales or manufacturing orders.

Click the buttons to the right of each row item to access additional information:

- 

History: access the stock move history of the product, displaying information about the quantity and description of why the product was moved from one location to another.

- 

Replenishment: access the[ reordering rules](../replenishment/reordering_rules.html)page for the product to create or manage methods of procuring the product.

- 

Locations: break down of on-hand quantity at multiple storage locations. Only available when the product is stored in multiple locations.

- 

Forecast: access the forecasted report to view on-hand, incoming, and outgoing quantities. Report also contains links to confirmed purchase, sales, or manufacturing orders. Only available when there are confirmed sales, purchase, or manufacturing orders for the product.

### Search options[](#search-options)

The Filters section allows users to search among pre-made and custom filters to find specific stock records.

- 

Published: display products published on the website. Only available with the* Website* app installed.

- 

Available in POS: display products available through the* Point of Sale* app.

- 

Available in Self: display products available in self order through the* Point of Sale* app. Appears in the search because the Available in Self Order checkbox was ticked in the Point of Sale section of a product form’s Sales tab. The option is only available when the Available in POS checkbox is ticked.

- 

Not available in Self: display products available in* PoS*, but not available in self order.

See also

[ Configure PoS products](https://youtu.be/REbA3TBhFa4)

- 

Can be Sold: display products that can be sold to customers. Appears in the search because the Can be Sold checkbox is ticked on the product form.

- 

Can be Purchased: display products that can be bought from vendors. Appears in the search because the Can be Purchased checkbox is ticked on the product form.

- 

Can be Recurring: show subscription products, indicated by ticking the Recurring checkbox on the product form. Only available with the* Subscription* app activated.

- 

Can be Rented: show products that can be loaned to customers for a certain time. Appears in the search because the Can be Rented checkbox was ticked on the product form. Only available with the* Rental* app installed.

- 

Can be Subcontracted: display products that can be produced by a third-party manufacturer. Available only with the* Manufacturing* app installed.

- 

Can be Expensed: show items that can be expensed. Only available with the* Expenses* app installed.

See also

[ Product type](../../product_management/configure/type.html)

The Group By section allows users to add pre-made and custom groupings to the search results.

- 

Product Type: group items by[ product type](../../product_management/configure/type.html).

- 

Product Category: group items by product category. To configure these, go to Inventory app ‣ Configuration ‣ Products: Product Categories.

- 

POS Product Category: group items by[ point of sale product categories](../../../../sales/point_of_sale/configuration.html).

To save the current applied filters and groupbys, so the same information can be easily accessed after closing this page, click Save current search.

Optionally, tick the Default filter checkbox to make this current view the default filter when opening the stock report. Or tick the Shared checkbox to make the search option available to other users.

Lastly, click the Save button.

See also

[ Search, filter, and group records](../../../../essentials/search.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/stock.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](locations.html)|
- [previous](forecast.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Warehouses and storage](../../warehouses_storage.html)»
- [Reporting](../reporting.html)»
- [Stock report]()