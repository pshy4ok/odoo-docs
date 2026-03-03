> Source: https://www.odoo.com/documentation/19.0/applications/sales/rental.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/rental.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/rental.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/rental.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/rental.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/rental.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/rental.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/rental.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/rental.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/rental.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/rental.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/rental.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/rental.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/rental.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/rental.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/rental.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/rental.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/rental.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/rental.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/rental.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/rental.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](rental/products.html)|
- [previous](subscriptions/subscriptions_deliveries.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Sales](../sales.html)»
- [Rental]()

# Rental[](#rental)

The Odoo** Rental** application provides comprehensive solutions to configure and manage rentals.

Send quotations, confirm orders, schedule rentals, register products when they are picked up and returned, and invoice customers from this single platform.

See also

- 

[ Odoo Rental: product page](https://www.odoo.com/app/rental)

- 

[Odoo Tutorials: Rental](https://www.odoo.com/slides/rental-48)
[

#### Manage deposits

 Learn how to create a refundable deposit for rental products.
](rental/manage_deposits.html)

## Dashboard[](#dashboard)

Upon opening the** Rental** application, the Rental Orders dashboard is revealed.

In the default Kanban view, all rentals are visible. Each rental card displays the customer name, the price of the rental, the related sales order number, along with the status of the rental.

On the left sidebar, the Rental Status for each rental can be found. Beneath that, the Invoice Status of the rentals is accessible. Clicking any option in the left sidebar filters the displayed rentals on the dashboard.

## Settings[](#settings)

To configure additional rental delay costs, availability of rental items, or minimum time of rental, navigate to Rental app ‣ Configuration ‣ Settings.

In the Rental section, there are options to configure Default Delay Costs and Default Padding Time. Also, there is the option to activate Rental Transfers.

- 

Default Delay Costs are additional costs for late returns.

- 

Default Padding Time represents the minimum amount of time between two rentals.

- 

Rental Transfers means stock deliveries and receipts can be used for rental orders.

In the Rent Online section, there are options to configure a Minimal Rental Duration and designate Unavailability days, or days during which pickup and return are not possible.

## Rental products[](#rental-products)

To view all products that can rented in the database, navigate to Rentals app ‣ Products. By default, the Rental search filter appears in the search bar.

Each product Kanban card displays that product’s name, rental price, and product image (if applicable).

See also

[ Manage deposits](rental/manage_deposits.html)

## Rental pricing[](#rental-pricing)

To adjust the rental pricing on a product, go to the Products page in the** Rental** app, then select the desired product or click New to create a new product from scratch.

On the product form, ensure the Rental checkbox is ticked. Then, open the Rental prices tab.

### Pricing[](#pricing)

Under the Pricing section of the Rental prices tab, designate custom rental prices and rental periods for the product.

To add pricing for a rental, click Add a price. Then, choose a* pricing period*(the unit of duration of the rental) in the Period column, or create a new pricing period by typing in the name and clicking Create.

Next, decide whether or not to apply this custom rental price to a specific Pricelist.

Lastly, enter the desired Price for that specific Period.

Note

 No limit exists on how many pricing lines can be added. Multiple pricing options for rental products are typically used to give discounts for customers who agree to longer rental durations.

Note

 Remember when considering pricing that renting for a day is usually limited to operating hours, not 24 hours. When determining pricing, keep in mind that a rental day typically refers to operating hours, not a full 24-hour period.

### Reservations[](#reservations)

Under the Reservations section of the Rental prices tab, there is the option to configure additional fines for any Hourly Fine or Daily Fine that the customer takes to return a rental.

Also, there is the option to set the Reserve product time, expressed in hours, to make the rental product temporarily unavailable between two rental orders. Such a feature may prove useful if maintenance or cleaning is required between rentals.

### Price computing[](#price-computing)

Odoo always uses two rules to compute the price of a product when a rental order is created:

- 

Only one price line is used.

- 

The cheapest line is selected.

Exercise

 Consider the following rental pricing configuration for a product:

- 

1 day: $100

- 

 3 days: $250

- 

 1 week: $500

 A customer wants to rent this product for eight days. What price will they pay?

After an order is created, Odoo selects the second line as this is the cheapest option. The customer has to pay three times ‘3 days’ to cover the rental’s eight days, for a total of $750.

- [Physical rental products](#)
  - [Settings](rental/products.html#settings)
  - [Rental products](rental/products.html#rental-products)
  - [Create a new physical product](rental/products.html#create-a-new-physical-product)
  - [Create a rental order](rental/products.html#create-a-rental-order)
  - [Create an invoice](rental/products.html#create-an-invoice)
  - [Customer signature](rental/products.html#customer-signature)
  - [Multi-location management and transfers](rental/products.html#multi-location-management-and-transfers)
  - [Pickup products](rental/products.html#pickup-products)
  - [Return products](rental/products.html#return-products)
  - [Print pickup and return receipts](rental/products.html#print-pickup-and-return-receipts)
- [Service rental products](#)
  - [Settings](rental/service_products.html#settings)
  - [App integration configuration](rental/service_products.html#app-integration-configuration)
  - [Rental services](rental/service_products.html#rental-services)
  - [Create a new service product](#)
    - [Configure rental price](rental/service_products.html#configure-rental-price)
  - [Create a rental order with a service product](rental/service_products.html#create-a-rental-order-with-a-service-product)
  - [Customer signature](#)
    - [Signing a document from an email link](rental/service_products.html#signing-a-document-from-an-email-link)
  - [Entering time for the rental order](rental/service_products.html#entering-time-for-the-rental-order)
  - [Create an invoice](rental/service_products.html#create-an-invoice)
  - [Pickup products](rental/service_products.html#pickup-products)
  - [Return products](rental/service_products.html#return-products)
- [Manage deposits](#)
  - [Configuration](rental/manage_deposits.html#configuration)
  - [Collect deposits from an optional product](rental/manage_deposits.html#collect-deposits-from-an-optional-product)
  - [Refund deposits upon return](rental/manage_deposits.html#refund-deposits-upon-return)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/rental.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](rental/products.html)|
- [previous](subscriptions/subscriptions_deliveries.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Sales](../sales.html)»
- [Rental]()