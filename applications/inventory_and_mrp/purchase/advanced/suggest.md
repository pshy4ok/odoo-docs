> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/purchase/advanced/suggest.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/purchase/advanced/suggest.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/purchase/advanced/suggest.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/purchase/advanced/suggest.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/purchase/advanced/suggest.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/purchase/advanced/suggest.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/purchase/advanced/suggest.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/purchase/advanced/suggest.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/purchase/advanced/suggest.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/purchase/advanced/suggest.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/purchase/advanced/suggest.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/purchase/advanced/suggest.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/purchase/advanced/suggest.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/purchase/advanced/suggest.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/purchase/advanced/suggest.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/purchase/advanced/suggest.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/purchase/advanced/suggest.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/purchase/advanced/suggest.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/purchase/advanced/suggest.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/purchase/advanced/suggest.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/purchase/advanced/suggest.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](analyze.html)|
- [previous](../advanced.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Purchase](../../purchase.html)»
- [Advanced](../advanced.html)»
- [Suggest quantities based on historical demand]()

# Suggest quantities based on historical demand[](#suggest-quantities-based-on-historical-demand)

For a straightforward push-based replenishment strategy, the* Suggest* feature recommends quantities to order on requests for quotations (RFQs) based on historical demand.

## Key parameters[](#key-parameters)

- 

*Replenish for*: future coverage window (days).

- 

*Based on*: period that defines historical demand: last 7 days, 30 days, 3 months, 12 months, or the same month or quarter the previous year.

- 

*Factor*: growth or decline factor (default 100%). After obtaining the total from the period, multiply the historical demand by this percentage to determine how much of the demand should be replenished. (e.g., input` 120%`if sales are projected to grow 20% more than the previous period)

## Demand calculation[](#demand-calculation)

To estimate demand, Odoo sums all[ validated deliveries](../../inventory/shipping_receiving/daily_operations/receipts_delivery_one_step.html#inventory-delivery-one-step),[components consumed in manufacturing orders](../../manufacturing/basic_setup/bill_configuration.html#manufacturing-basic-setup-setup-components)(MOs), or used to[ resupply subcontractors](../../manufacturing/subcontracting/subcontracting_resupply.html)coming from the warehouse specified on the RFQ in the* Based on* period. The* average daily demand* is this sum of outgoing moves divided by the number of days in the* Based on* period, multiplied by* Factor*. The* estimated demand* is the* average daily demand* multiplied by* Replenish For* days.
\[\begin{split}Average~Daily~Demand = \frac{Delivered~or~Consumed~Items}{Based~on~Days} \times Factor \\ \\ Estimated~Demand = Average~Daily~Demand \times Replenish~for~Days\end{split}\]

Note

 Only Assigned or Confirmed moves are taken into account in the* average daily demand* calculations, sales quotations or manufacturing orders in Draft are not taken into account until validated.

Tip

 In a multi-warehouse setup, internal deliveries are also counted in demand estimation. In the case of a central warehouse dispatching products to individual stores, the* average daily demand* of the central warehouse will include internal transfers to individual stores.

## Recommended quantity[](#recommended-quantity)

To find the suggested quantity, Odoo deducts the* estimated demand* from the current stock available quantity and all incoming shipments.
\[Recommended~Quantity = Estimated~Demand - (Available~Stock + Incoming~Stock)\]

Example

 In[ example 1](#purchase-advanced-example-suggestion), Odoo recommends` 19` units to* Replenish for*` 14` days* Based on* the past month’s` 40` delivered units.

## Prerequisite setup[](#prerequisite-setup)

- 

**Purchase** and** Inventory** apps must be[ installed](../../../general/apps_modules.html#general-install).

- 

[Validate at least one delivery order](../../inventory/shipping_receiving/daily_operations/receipts_delivery_one_step.html#inventory-delivery-one-step)for each product.

Ensures there is a past delivery record so the system can calculate average daily demand.

- 

[Add a vendor to the vendor pricelist](../manage_deals/rfq.html#purchase-manage-deals-vendor-pricelist)with a purchase price for each product.

The* Suggest* feature is vendor-specific, so each product needs a matching vendor for accurate purchase quantity and price calculations.

- 

Set the* Product Type* to* Goods* and ensure the product is[ Tracked by quantity](../../inventory/product_management/configure/type.html#inventory-product-management-manufacture).

Ensures the system can manage stock levels and calculate recommended replenishment quantities for tangible items.

## Suggest quantities to order[](#suggest-quantities-to-order)

To suggest quantities based on past sales, navigate to the Purchase app. Create a New RFQ or select an existing one.

In the RFQ, set the Vendor field to the chosen supplier.

In the Products tab, click the Catalog button to view that vendor’s items.

Important

 Verify that each product in the catalog is configured with the chosen vendor and that the Purchase Order is in the RFQ stage

 Tip

 By default, products listed in the product catalog are filtered by vendor.

Remove the filter in the search bar to view all items or use the built-in** Group By for Product Category.

Inside the Catalog, toggle Suggest in the left sidebar to activate the feature. Complete its fields as follows:

- 

Replenish for: Number of days intended to stock products.

- 

Based on: There are two inputs:

  - 

Period: select the time frame that represents historical demand (e.g.,Last 30 Days,April 2024).

  - 

Growth factor %: scale the demand up or down (e.g., 120% for 20% growth, 30% for 70% drop).

- 

The total in the bottom shows the order value. Odoo multiplies the vendor’s* Unit Price* by the suggested quantity.

Once the parameters are confirmed, click Add All to add all suggestions to the order. Adjust amounts if needed, then click Back to Quotation to confirm the final numbers on the RFQ.

## Example Workflow[](#example-workflow)

### Recommend at 100% growth[](#recommend-at-100-growth)

A company needs to replenish orchids for 14 days, referencing the last 30 days of historical data, assuming the revenue growth is the same this month, at 100%.

Delivered/consumed within the period:

- 

20 units delivered 15 days ago in a` WH/OUT` operation.

- 

20 units delivered 1 day ago

- 

 Total: 40 units in the last 30 days

####  Variables[](#variables)

- 

Replenish for: 14 days

- 

 Based on: 30 days

  - 

 total delivered/consumed in the period: 40 units

- 

 Factor: 100%
\[Average~Daily~Demand = \frac{40}{30} \approx 1.33 \text{ units/day}\]

#### Suggested quantity[](#suggested-quantity)
\[Suggested~Quantity = 1.33 \times 14 \approx 18.67 \text{ (rounded to 19 units)}\]

Suggestion to purchase 19 orchids. Since the* Unit Price* is $3,\($3 \times 19 = $57\), which is the total amount displayed.[](#id3)

### Planning for Mother’s Day[](#planning-for-mother-s-day)

To better plan for the upcoming Mother’s day week, the company changes* Based on* to the same month last year (May 2024). As the business has grown since then, they also decide to add a 120% growth factor.

#### Variables[](#id1)

- 

Replenish for 7 days

- 

 Based on: May 2024,

  - 

total delivered/consumed in the entire May 2024 month: 361 units

- 

 Factor: 120%
\[Average~Daily~Demand = \frac{361}{30} \times 1.20 \approx 14.44 \text{ units/day}\]

#### Suggested quantity[](#id2)
\[Suggested~Quantity = 14.44 \times 7 \approx 101.08 \text{ (rounded up to 102 units)}\]

Suggestion to purchase 102 orchids. Each orchid costs $3 with the chosen vendor, so\($3 \times 102 = $306\).[](#id4)

## Best practices[](#best-practices)

- 

Validate historical data

 Forecasts are based on validated delivery orders, manufacturing orders, and other inventory actions that consume quantities. For delivery orders, the* Effective Date* field is considered the date the quantities were consumed.

- 

Maintain accurate vendor pricelists

 Review and update vendor pricelists to reflect the latest pricing and supplier information to ensure correct suggestions.

- 

Test sales projections based on seasonality

 Reference prior months or quarters to capture seasonal fluctuations and experiment with growth and decline factors to project sales.

- 

Review suggestions critically

 Although the tool provides a baseline recommendation, always apply business judgment. Market changes, promotions, and upcoming events can affect actual demand.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/purchase/advanced/suggest.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](analyze.html)|
- [previous](../advanced.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Purchase](../../purchase.html)»
- [Advanced](../advanced.html)»
- [Suggest quantities based on historical demand]()