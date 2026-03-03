> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/manufacturing/subcontracting.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/manufacturing/subcontracting.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/manufacturing/subcontracting.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/manufacturing/subcontracting.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/manufacturing/subcontracting.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/manufacturing/subcontracting.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/manufacturing/subcontracting.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/manufacturing/subcontracting.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/manufacturing/subcontracting.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/manufacturing/subcontracting.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/manufacturing/subcontracting.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/manufacturing/subcontracting.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/manufacturing/subcontracting.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/manufacturing/subcontracting.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/manufacturing/subcontracting.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/manufacturing/subcontracting.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/manufacturing/subcontracting.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/manufacturing/subcontracting.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/manufacturing/subcontracting.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/manufacturing/subcontracting.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/manufacturing/subcontracting.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](subcontracting/subcontracting_basic.html)|
- [previous](shop_floor/shop_floor_tracking.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Supply Chain](../../inventory_and_mrp.html)»
- [Manufacturing](../manufacturing.html)»
- [Subcontracting]()

# Subcontracting[](#subcontracting)

In manufacturing,*subcontracting* is the process of a company engaging a third-party manufacturer, or subcontractor, to manufacture products that are then sold by the contracting company.

Subcontracting provides a variety of benefits for both the contracting company and the subcontractor.

For the contracting company, subcontracting allows them to sell a wide variety of manufactured products, without having to worry about investing in and maintaining the equipment and labor required to handle the manufacturing themselves.

This helps contracting companies stay flexible throughout economic cycles, as they can easily increase or decrease their engagements with subcontractors, as necessitated by the current moment. It also means they are able to focus on tasks they excel at, while delegating more specialized work to subcontractors.

On the other side of the relationship, subcontracting allows subcontractors to specialize in more niche areas of production, which might not be as profitable outside the bounds of a subcontracting engagement. In certain arrangements, it also provides them with the flexibility to choose which projects they accept or decline, and how many they work on at any given time.

In Odoo, companies can configure their subcontracting workflows based on a variety of different factors, including how components are sourced, and what happens to finished products once they are manufactured.
[

#### Basic subcontracting

 Subcontract products without supplying the subcontractor with components.
](subcontracting/subcontracting_basic.html)[

#### Resupply subcontractor

 Ship components to a subcontractor each time a PO for a subcontracted product is confirmed.
](subcontracting/subcontracting_resupply.html)[

#### Dropship to subcontractor

 Dropship components to a subcontractor each time a PO for a subcontracted product is confirmed.
](subcontracting/subcontracting_dropship.html)

## Configuration[](#configuration)

To enable subcontracting in Odoo, navigate to Manufacturing app ‣ Configuration ‣ Settings, and tick the checkbox next to the Subcontracting setting, under the Operations heading. Then, click Save.

With subcontracting enabled, a few different features become available in Odoo:

- 

On bills of materials (BoMs), the* BoM Type* field now includes a* Subcontracting* option. Enabling the* Subcontracting* BoM type designates the BoM’s product as a subcontracted product, which means Odoo knows that it is produced by a subcontractor, and not by the company that owns the Odoo database.

- 

Two subcontracting routes become available in the* Inventory* app, and can be assigned to specific products, on the* Inventory* tab of their product pages:

  - 

*Resupply Subcontractor on Order*

  - 

* Dropship Subcontractor on Order*

##  Subcontracting workflows[](#subcontracting-workflows)

In Odoo, there are three subcontracting workflows, the main difference between them being* how* the subcontractor obtains the necessary components:

- 

In the* basic* subcontracting workflow, the subcontractor is fully responsible for obtaining the components. This workflow is outlined in the[ Basic subcontracting](subcontracting/subcontracting_basic.html)documentation.

- 

In the* Resupply Subcontractor on Order* workflow, the contracting company sends the components from their warehouse to the subcontractor. This workflow is outlined in the[ Resupply subcontractor](subcontracting/subcontracting_resupply.html)documentation.

- 

In the* Dropship Subcontractor on Order* workflow, the contracting company purchases the components from a vendor, and has them delivered directly to the subcontractor. This workflow is outlined in the[ Dropship to subcontractor](subcontracting/subcontracting_dropship.html)documentation.

In addition to how a subcontractor obtains components, it is also necessary to consider why a product is being subcontracted, as well as what happens to products once they are manufactured by the subcontractor.

In terms of why a product is being subcontracted, the two main reasons are to fulfill a customer order, or to replenish the quantity of stock on-hand.

In terms of what happens to products once they are manufactured, they can either be shipped to the contracting company, or dropshipped directly to an end customer.

Each of the three subcontracting workflows described above can be configured to facilitate any of these possibilities, and the methods for doing so are outlined in their respective documentation.

## Subcontracted product valuation[](#subcontracted-product-valuation)

The valuation of a subcontracted product depends upon a few different variables:

- 

The cost of the required components, if provided by the contracting company; from here on referred to as` C`.

- 

The price paid to the subcontractor for the service of manufacturing the subcontracted product; from here on referred to as` M`.

- 

The cost of shipping components to the subcontractor, and having them shipped back to the contracting company; from here on referred to as` S`.

- 

The cost of dropshipping, if the components are shipped by the subcontractor to the end customer; from here on referred to as` D`.

- 

Any other associated costs, like import taxes, etc.; from here on referred to as` x`.

Therefore, the total valuation of a subcontracted product (`P`) can be represented by the following equation:
\[P = C + M + S + D + x\]

It is important to note that not every subcontracted product valuation will include all of these variables. For example, if the product is not dropshipped to the end customer, then there is no need to factor in the cost of dropshipping.

- [Basic subcontracting](#)
  - [Configuration](#)
    - [Configure product](subcontracting/subcontracting_basic.html#configure-product)
    - [Configure BoM](subcontracting/subcontracting_basic.html#configure-bom)
  - [Basic subcontracting workflow](#)
    - [Create SO](subcontracting/subcontracting_basic.html#create-so)
    - [Process PO](subcontracting/subcontracting_basic.html#process-po)
    - [Process receipt or dropship order](#)
      - [Process receipt](subcontracting/subcontracting_basic.html#process-receipt)
      - [Process dropship order](subcontracting/subcontracting_basic.html#process-dropship-order)
    - [Process delivery order](subcontracting/subcontracting_basic.html#process-delivery-order)
- [Basic subcontracting lead times](#)
  - [Configuration](#)
    - [Product delivery lead time](subcontracting/basic_subcontracting_lead_times.html#product-delivery-lead-time)
  - [Lead time workflow](subcontracting/basic_subcontracting_lead_times.html#lead-time-workflow)
- [Resupply subcontractor](#)
  - [Configuration](#)
    - [Configure product](subcontracting/subcontracting_resupply.html#configure-product)
    - [Configure BoM](subcontracting/subcontracting_resupply.html#configure-bom)
    - [Configure components](subcontracting/subcontracting_resupply.html#configure-components)
  - [Resupply subcontractor on order workflow](#)
    - [Create SO](subcontracting/subcontracting_resupply.html#create-so)
    - [Process PO](subcontracting/subcontracting_resupply.html#process-po)
    - [Process Resupply Subcontractor order](subcontracting/subcontracting_resupply.html#process-resupply-subcontractor-order)
    - [Process receipt or dropship order](#)
      - [Process receipt](subcontracting/subcontracting_resupply.html#process-receipt)
      - [Process dropship order](subcontracting/subcontracting_resupply.html#process-dropship-order)
    - [Process delivery order](subcontracting/subcontracting_resupply.html#process-delivery-order)
- [Resupply subcontracting lead times](#)
  - [Configuration](#)
    - [Product delivery lead time](subcontracting/resupply_subcontracting_lead_times.html#product-delivery-lead-time)
    - [Product manufacturing lead time](subcontracting/resupply_subcontracting_lead_times.html#product-manufacturing-lead-time)
    - [Resupply subcontracting workflow](subcontracting/resupply_subcontracting_lead_times.html#resupply-subcontracting-workflow)
- [Dropship to subcontractor](#)
  - [Configuration](#)
    - [Configure product](subcontracting/subcontracting_dropship.html#configure-product)
    - [Configure bill of materials](subcontracting/subcontracting_dropship.html#configure-bill-of-materials)
    - [Configure Components](subcontracting/subcontracting_dropship.html#configure-components)
  - [Dropship subcontractor on order workflow](#)
    - [Create an SO](subcontracting/subcontracting_dropship.html#create-an-so)
    - [Process subcontractor PO](subcontracting/subcontracting_dropship.html#process-subcontractor-po)
    - [Confirm vendor RfQ](subcontracting/subcontracting_dropship.html#confirm-vendor-rfq)
    - [Process Dropship Subcontractor order](subcontracting/subcontracting_dropship.html#process-dropship-subcontractor-order)
    - [Process receipt or dropship order](subcontracting/subcontracting_dropship.html#process-receipt-or-dropship-order)
    - [Process delivery order](subcontracting/subcontracting_dropship.html#process-delivery-order)
- [Dropship subcontracting lead times](#)
  - [Configuration](#)
    - [Product delivery lead time](subcontracting/dropship_subcontracting_lead_times.html#product-delivery-lead-time)
    - [Product manufacturing lead time](subcontracting/dropship_subcontracting_lead_times.html#product-manufacturing-lead-time)
    - [Component delivery lead time](subcontracting/dropship_subcontracting_lead_times.html#component-delivery-lead-time)
  - [Dropship subcontracting workflow](subcontracting/dropship_subcontracting_lead_times.html#dropship-subcontracting-workflow)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/manufacturing/subcontracting.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](subcontracting/subcontracting_basic.html)|
- [previous](shop_floor/shop_floor_tracking.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Supply Chain](../../inventory_and_mrp.html)»
- [Manufacturing](../manufacturing.html)»
- [Subcontracting]()