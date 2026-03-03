> Source: https://www.odoo.com/documentation/19.0/applications/sales/sales/sales_quotations.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/sales/sales_quotations.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/sales/sales_quotations.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/sales/sales_quotations.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/sales/sales_quotations.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/sales/sales_quotations.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/sales/sales_quotations.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/sales/sales_quotations.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/sales/sales_quotations.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/sales/sales_quotations.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/sales/sales_quotations.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/sales/sales_quotations.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/sales/sales_quotations.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/sales/sales_quotations.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/sales/sales_quotations.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/sales/sales_quotations.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/sales/sales_quotations.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/sales/sales_quotations.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/sales/sales_quotations.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/sales/sales_quotations.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/sales/sales_quotations.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](sales_quotations/create_quotations.html)|
- [previous](../sales.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Sales](../../sales.html)»
- [Sales](../sales.html)»
- [Sales quotations]()

# Sales quotations[](#sales-quotations)

A* sales quotation* or quote is a document sent to a customer that outlines the estimated costs and terms for goods and services. Once accepted, a quotation can be converted into a sales order, which serves as the final agreement before delivery and invoicing.

## Sales flow overview[](#sales-flow-overview)

Quotations fit into a broader sales flow that connects different stages of customer interactions from initial interest to payment.

The typical flow follows these steps:

- 

*Quotation*: A proposal sent to the customer with product details and pricing.

- 

*Sales order*: Created automatically when the customer accepts the quotation, confirming the sale.

- 

*Delivery*(if applicable): Products are shipped or services are delivered.

- 

*Invoice*: The final bill is issued based on the sales order or delivered products/services.

- 

*Payment*: The customer settles the invoice, completing the sales cycle.

This flow helps businesses track the entire lifecycle of a sale while keeping information consistent across apps.

In Odoo, quotations are configured in the** Sales** app. They can also be generated from other apps as part of the sales workflow:

- 

**CRM**:[Convert opportunities](../crm/acquire_leads/send_quotes.html)into quotes to follow up on potential deals.

- 

**Helpdesk**:[Generate quotes from tickets](../../services/helpdesk/advanced/after_sales.html)when offering paid services or products.

- 

**Subscriptions**:[Offer recurring services](../subscriptions.html)before starting an automatic billing cycle.
[

#### Create quotations

 Create, configure, and send quotations to customers.
](sales_quotations/create_quotations.html)[

#### Quotation templates

 Configure and use quotation templates to send tailor-fit quotations at a quicker pace.
](sales_quotations/quote_template.html)[

#### Optional products

 Offer useful and related products to customers to increase sales.
](sales_quotations/optional_products.html)[

#### Online signatures for order confirmations

 Customers have the ability to confirm orders via online signatures, directly on sales orders.
](sales_quotations/get_signature_to_validate.html)[

#### Online payment order confirmation

 Customers have the ability to confirm orders via online payment, directly on sales orders.
](sales_quotations/get_paid_to_validate.html)[

#### Quotation Deadlines

 Set deadlines on quotations to encourage customers to act in a timely manner when closing business deals.
](sales_quotations/deadline.html)[

#### Deliver orders and invoices to different addresses

 Specify separate customer delivery and invoicing addresses on quotations.
](sales_quotations/different_addresses.html)[

#### Product variants on quotations and sales orders

 Add product variants to sales orders to provide additional options for single products.
](sales_quotations/orders_and_variants.html)[

#### PDF quote builder

 Add custom PDF files to quotations to elevate the document’s headers and designs.
](sales_quotations/pdf_quote_builder.html)

## Sales quotations in business deals[](#sales-quotations-in-business-deals)

Sales quotations serve as a key step in the sales process, bridging the gap between a customer’s initial inquiry about goods and services and the final contractual agreement for payment and delivery. The quotation also provides transparency in pricing, helping both parties negotiate and finalize the terms before making a commitment.

Sales quotations play a crucial role in business transactions by defining the scope and cost of what is being sold to the end-customer; setting clear expectations on pricing, delivery, tax, and payment terms; and providing a documented stage where the business deal can be negotiated before agreed upon.

## Key components of a sales quotation[](#key-components-of-a-sales-quotation)

A well-structured sales quotation comprises the following:

- 

Quotation number and date: A unique identifier for tracking and reference, as well as the[ dates of issue and expiration](sales_quotations/deadline.html). In Odoo** Sales** app, the quotation number is assigned under a standard naming convention once it is confirmed.

- 

Customer information: Customer name and contact information, as well as[ invoicing and delivery address](sales_quotations/different_addresses.html).

- 

Products and services: Itemized listing of items to be purchased, including quantity, specifications (as needed), and unit price.

- 

Payment terms and[ pricelists](products_prices/prices/pricing.html): Configured agreements and rules for the pricing and payment of this particular sales quotation.

- 

Special pricing: Optional[ discounts and promotional pricing](products_prices/prices/pricing.html)to update and/or modify individual product lines.

- 

Total cost and currency: Summary totals of product or service and shipping prices, including relevant taxes.

In Odoo’s** Sales** app, quotations can include additional details and configurations that add more detail and information, such as[ quotation templates](sales_quotations/quote_template.html),[subscription plans](../subscriptions.html), and[ sales team referrer name](sales_quotations/create_quotations.html).

- [Create quotations](sales_quotations/create_quotations.html)
- [Quotation templates](sales_quotations/quote_template.html)
- [Margins](sales_quotations/margin.html)
- [Optional products](sales_quotations/optional_products.html)
- [Online signatures for order confirmations](sales_quotations/get_signature_to_validate.html)
- [Online payment order confirmation](sales_quotations/get_paid_to_validate.html)
- [Quotation deadlines](sales_quotations/deadline.html)
- [Deliveries and invoices to different addresses](sales_quotations/different_addresses.html)
- [Product variants on quotations and sales orders](sales_quotations/orders_and_variants.html)
- [PDF quote builder](sales_quotations/pdf_quote_builder.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/sales/sales_quotations.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](sales_quotations/create_quotations.html)|
- [previous](../sales.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Sales](../../sales.html)»
- [Sales](../sales.html)»
- [Sales quotations]()