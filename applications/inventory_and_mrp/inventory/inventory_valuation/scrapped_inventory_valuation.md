> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/inventory_valuation/scrapped_inventory_valuation.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/inventory_valuation/scrapped_inventory_valuation.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/inventory_valuation/scrapped_inventory_valuation.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/inventory_valuation/scrapped_inventory_valuation.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/inventory_valuation/scrapped_inventory_valuation.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/inventory_valuation/scrapped_inventory_valuation.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/inventory_valuation/scrapped_inventory_valuation.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/inventory_valuation/scrapped_inventory_valuation.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/inventory_valuation/scrapped_inventory_valuation.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/inventory_valuation/scrapped_inventory_valuation.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/inventory_valuation/scrapped_inventory_valuation.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/inventory_valuation/scrapped_inventory_valuation.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/inventory_valuation/scrapped_inventory_valuation.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/inventory_valuation/scrapped_inventory_valuation.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/inventory_valuation/scrapped_inventory_valuation.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/inventory_valuation/scrapped_inventory_valuation.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/inventory_valuation/scrapped_inventory_valuation.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/inventory_valuation/scrapped_inventory_valuation.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/inventory_valuation/scrapped_inventory_valuation.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/inventory_valuation/scrapped_inventory_valuation.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/inventory_valuation/scrapped_inventory_valuation.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../../manufacturing.html)|
- [previous](valuation_by_lots.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Inventory](../../inventory.html)»
- [Inventory valuation](../inventory_valuation.html)»
- [Account for scrapped goods]()

# Account for scrapped goods[](#account-for-scrapped-goods)

It’s essential to strike a balance between having sufficient stock on hand to meet demand while avoiding overpurchasing. When working with perishable products, or when inventoried goods have defects that prevent the product from being sold, occasionally, products must be scrapped and removed from inventory. It’s important to account for these losses in the[ Profit and Loss report](../../../finance/accounting/reporting.html#accounting-reporting-profit-and-loss).

Generally, follow this process to account for scrapped goods in the* Profit and Loss* report:

- 

[Enable settings in the Inventory configuration](#inventory-inventory-valuation-scrap-enable).

- 

[Configure the product category](#inventory-inventory-valuation-scrap-category).

- 

[Set up a scrap location and its scrap journal](#inventory-inventory-valuation-scrap-location).

- 

[Scrap products](#inventory-inventory-valuation-scrap-products).

- 

[View scrapped products in the Profit and Loss report](#inventory-inventory-valuation-view-profit-loss).

## Enable settings[](#enable-settings)

To ensure scrapped goods can be seen in the* Profit and Loss* report, open Inventory app ‣ Configuration ‣ Settings. In the Warehouse section, enable Storage Locations.

## Configure the product category[](#configure-the-product-category)

Next, configure the product category. Open Inventory app ‣ Configuration ‣ Categories. Open or create a product category.

Next, set the Costing Method to either First In First Out (FIFO)or Average Cost (AVCO):

- 

First In First Out (FIFO): Inventory is valued, and the cost of goods sold (COGS) is calculated by assuming the oldest items purchased are the first ones sold, tracking costs by specific receipt lots. It’s a precise method for fluctuating costs, and requires tracking units by their entry time (load/serial numbers) for accurate removal from stock.

- 

Average Cost (AVCO): Inventory value is calculated by dynamically averaging the cost of all units in stock, updating with each new purchase or manufacturing receipt to reflect fluctuating prices, making it ideal for varied vendor costs, with the system automatically recalculating the unit cost and value for assets and COGS. Odoo handles the math, adjusting the average cost automatically as products are bought or sold, but doesn’t change it when products sell, only updating when new stock arrives at a different price.

Next, set the Inventory Valuation field to Perpetual (at invoicing). This setting ensures that real-time journal entries are created in the* Accounting* app whenever stock enters or leaves the company’s warehouse.

## Set up a scrap location and its scrap journal[](#set-up-a-scrap-location-and-its-scrap-journal)

Next, you must create or edit an existing scrap location. Open Inventory app ‣ Configuration ‣ Locations. Open an existing location or create a new one by clicking New.

Note

 By default, the Locations list is filtered to show only internal locations. Remove this filter to view all locations, including* Inventory Loss* locations.

Update the Location Type field to select Inventory Loss.

Specify a Loss Account by selecting the account used for scrapped goods.

Example

 The` WH/Scrap` location is an Inventory Loss location that uses the` 600001 Scrapped Goods` journal as its Loss Account.

## Scrap products[](#scrap-products)

After the product category and location are set up,[products can be scrapped](../warehouses_storage/inventory_management/scrap_inventory.html). Be sure to select the scrap location in the Scrap Location field.

Example

` 20` units of` Under-Eye Masks` are scrapped to` WH/Scrap`.

## View scrapped products in the Profit and Loss report[](#view-scrapped-products-in-the-profit-and-loss-report)

After products have been scrapped to the correct scrap location, view items scrapped to it in the Profit and Loss report. Open Accounting app ‣ Reporting ‣ Profit and Loss. To view the scrap order in the report, under the Gross Profit section, expand the Expense category. Search for the scrap journal in the list and click the**(vertical ellipsis)icon next to the scrap account and select General Ledger.

Example

`$100` worth of` Under-Eye Masks` appear as a debit in the Profit and Loss’ General Ledger.

See also

[ Profit and Loss report](../../../finance/accounting/reporting.html#accounting-reporting-profit-and-loss)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/inventory_valuation/scrapped_inventory_valuation.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../../manufacturing.html)|
- [previous](valuation_by_lots.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Inventory](../../inventory.html)»
- [Inventory valuation](../inventory_valuation.html)»
- [Account for scrapped goods]()