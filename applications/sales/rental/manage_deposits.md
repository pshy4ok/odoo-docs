> Source: https://www.odoo.com/documentation/19.0/applications/sales/rental/manage_deposits.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/rental/manage_deposits.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/rental/manage_deposits.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/rental/manage_deposits.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/rental/manage_deposits.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/rental/manage_deposits.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/rental/manage_deposits.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/rental/manage_deposits.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/rental/manage_deposits.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/rental/manage_deposits.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/rental/manage_deposits.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/rental/manage_deposits.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/rental/manage_deposits.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/rental/manage_deposits.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/rental/manage_deposits.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/rental/manage_deposits.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/rental/manage_deposits.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/rental/manage_deposits.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/rental/manage_deposits.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/rental/manage_deposits.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/rental/manage_deposits.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../../websites.html)|
- [previous](service_products.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Sales](../../sales.html)»
- [Rental](../rental.html)»
- [Manage deposits]()

# Manage deposits[](#manage-deposits)

Requiring fixed deposits is common in many rental scenarios; such as collecting security deposits.

This document covers the standard options for[ configuring](#rental-manage-deposits-config),[collecting](#rental-manage-deposits-product)and[ refunding](#rental-manage-deposits-refund)deposits within the** Rentals** app.

## Configuration[](#configuration)

First, create a* deposit service product* for each rental product that requires a deposit.

To do so, go to Rental ‣ Products and create a New product.

On the product form, give the product a name that indicates it is a deposit.

Example

 If this deposit service product is intended for the* Digital Camera* rental product, the name may be entered as` Digital Camera Deposit`.

Next, set the Product Type to Service, the Invoicing Policy to Delivered quantities and then assign a Sales Price with the amount to collect for the deposit. Choose whether or not to include Sales Taxes for this deposit service product.

Finally,**(save)the deposit service product.

## Collect deposits from an optional product[](#collect-deposits-from-an-optional-product)

On the rental product’s form, go to the Sales tab and add the[ deposit service product](#rental-manage-deposits-config)to the Optional Products.

Be sure to configure the rental product’s prices on the[ Rental prices](../rental.html#rental-pricing)tab.

With the above configuration, a[ rental order](products.html#rental-order)can be created.

Important

 After selecting the rental product in the Order Lines tab, be sure to** Add the deposit service product in the Configure your product pop-up.

The Configure your product pop-up only appears if the optional product is set on the rental product.

Tip

 If[ eCommerce](../../websites/ecommerce.html)is installed, add an Ecommerce Description stating the deposit is required in the rental product’s Sales tab.

When a customer adds the rental product to their cart, a Configure your product pop-up displays the deposit service product under Available options.

Once the customer clicks** Add the rental product and the deposit service product are added to their cart.

## Refund deposits upon return[](#refund-deposits-upon-return)

Once a customer[ returns the rented product](products.html#rental-return-products), reimburse their deposit with a[ credit note](../../finance/accounting/customer_invoices/credit_notes.html)from the invoice, and change the* delivered quantity* to` 0` on the linked sales order.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/rental/manage_deposits.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../../websites.html)|
- [previous](service_products.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Sales](../../sales.html)»
- [Rental](../rental.html)»
- [Manage deposits]()