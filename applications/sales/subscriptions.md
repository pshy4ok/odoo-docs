> Source: https://www.odoo.com/documentation/19.0/applications/sales/subscriptions.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/subscriptions.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/subscriptions.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/subscriptions.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/subscriptions.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/subscriptions.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/subscriptions.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/subscriptions.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/subscriptions.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/subscriptions.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/subscriptions.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/subscriptions.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/subscriptions.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/subscriptions.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/subscriptions.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/subscriptions.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/subscriptions.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/subscriptions.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/subscriptions.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/subscriptions.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/subscriptions.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](subscriptions/ecommerce.html)|
- [previous](point_of_sale/reporting.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Sales](../sales.html)»
- [Subscriptions]()

# Subscriptions[](#subscriptions)

The Odoo** Subscriptions** app is designed to manage recurring revenue through subscription-based products or services. It supports automated invoicing, renewal management, and customer lifecycle tracking.

Subscriptions can be created manually or automatically through online sales, with varying options for recurring billing. The app integrates with other Odoo modules such as** Invoicing**,**CRM**,**Sales**, and** Helpdesk** to support end-to-end subscription workflows.
[

#### Renew a subscription

 Understand the core management activity for subscriptions
](subscriptions/renewals.html)[

#### Upsell a subscription

 Offer more value for current subscribers on the same sales order
](subscriptions/upselling.html)[

#### Close a subscription

 Customize subscription plan templates tailored to various product offerings
](subscriptions/closing.html)[

#### eCommerce integration

 Offer subscription products through your Odoo eCommerce store
](subscriptions/ecommerce.html)

See also

- 

[ Odoo Tutorials: Subscriptions](https://www.odoo.com/slides/subscription-20)

## Set up recurring plans[](#set-up-recurring-plans)

To get started with subscription products in Odoo,*recurring plans*(previously known as* recurrence periods*) must first be configured.

Recurring plans are the time windows in which subscriptions are active before they renew again. While a subscription is active, customers receive products or services, and may also have access to additional benefits such as support desk triage. In terms of payment, these recurring plans designate how often the customer is charged in order to maintain the benefits of their subscription.

To configure recurring plans, go to Subscriptions app ‣ Configuration ‣ Recurring Plans.

By default, the** Subscriptions** app includes a number of common recurring plans already available, such as Monthly and Yearly.

Create a new recurring plan by clicking New on the Recurring Plans dashboard, to reveal a blank form where the plan Name,DETAILS,SELF-SERVICE and Pricing field values are specified.

Important

 The` Days` unit of measure* cannot* be used as a Billing Period for subscription products. The daily recurrence period in Odoo is designated for rentals, and** cannot** be added to subscription-based sales orders.

This limitation is there to avoid sales orders that would generate daily invoices.

### DETAILS section[](#details-section)

After giving the recurring plan a suitable Name(e.g.`Monthly`,`Bi-weekly`,`Quarterly`, etc.), proceed to the form’s DETAILS section to fill out the following configuration fields:

- 

Billing Period: determines the frequency with which the subscription is billed. Set the unit of time (Weeks,Months, or Years) in the drop-down menu and the numerical value in the corresponding text field.

- 

Automatic Closing: a numerical value, in days, where the subscription is set to close automatically if payment is not made.

Example

 If a subscription is set to renew on the 1st of every month, and the Automatic Closing value is set to` 15` Days, then the subscription will close on the 16th of that month if payment is not received.

- 

Align to Period Start: sets new and recurring subscription plans to bill on the first day of the next Billing Period. When a subscription plan is purchased in the middle of a billing period, the invoice shows a reduced cost. Setting a custom period start dates (such as the 5th of each month) requires custom development and is not available by default.

Example

 On the 15th of July, a customer purchases a monthly subscription for a streaming service. Selecting Align to Period Start for this recurring plan configures this subscription to bill on the 1st of each month. The subscription begins as soon as payment is confirmed. The quotation shows the full cost of the subscription for July 1 - 31, but the invoice shows an adjusted cost for July 15 - 31. On the 1st of August, the customer is charged the full price for the month’s subscription.

- 

Company: optional assignment, if the database has[ Multi-company](../general/companies/multi_company.html)functionality enabled. Assigning this value will make the recurring plan available for that company’s location, specifically.

- 

Invoice Email Template: assigns a specific email template to be used in subscriptions invoicing communications. The default assignment here is` Invoice:Sending` which contains various dynamic fields that autopopulate specific variables across the Subject field and Content tab, such as the customer’s name, invoice number, total amount invoiced, etc.

Tip

 Although this field is optional, it is recommended to use it since this type of communication fulfills good business practices around price transparency, regular customer communication (especially as it relates to charged amounts), and helps build contextual financial documentation around recurring revenues.

The` Invoice:Sending` email template is accessible by clicking the**(Internal link) that appears after hovering over the Invoice Email Template drop-down field in the Recurring Plans form.[](#id1)

### SELF-SERVICE section[](#self-service-section)

The following optional fields enable customers to take administrative actions on their own subscriptions. Enabling any of these options may decrease customer service request volume or increase customer lifetime value (LTV).

- 

Closable: checking this box will give customers the power to close their own subscriptions. Consider enabling this option to reduce customer service requests and improve the overall customer experience; customers that can manage their own subscriptions in this way helps offload tedious tasks for sales and support teams, and reduces the likelihood of negative reviews.

Tip

 Although this option is generally advisable to enable, sales teams with strong customer offboarding processes may consider leaving this option unchecked in order to force an interaction that might save the subscription or a different form of recurring revenue (such as in the case of a lesser subscription or a new trial period with an alternative plan).

- 

Add Products: allows customers to add new products or edit existing product quantities to their recurring sales orders, thereby enabling customer-driven upselling. When enabled,[Upsell quotations](subscriptions/upselling.html)are generated in Odoo whenever a customer performs a quantitative adjustment on their sales order product lines.

- 

Renew: enabling this allows customers to manually create a[ Renewal quotation](subscriptions/renewals.html)for their subscription.

- 

Optional Plans: adding values here from the drop-down field menu enables customers to switch their subscription plans, in which case a new subscription quotation or renewal quote is created to accommodate the change request.

### Pricing tab[](#pricing-tab)

Make product-specific pricing adjustments, as part of the recurring plan, by adding them to the Pricing tab order lines. Sequentially add the Products, along with any respective Product Variants, and then assign a Pricelist(if available) and a Recurring Price.

Note

 Price rules that are added here take precedent over the default pricing information on the subscription product’s form. This is meant to accommodate deals, discounts, and similar pricing adjustment strategies that would incentivize customers to purchase the recurring plan.

### Smart buttons[](#smart-buttons)

At the top of the individual Recurring Plans form, are two smart buttons to aid in navigating the recurring revenue sources attached to the plan:

- 

Subscriptions: shows the number of active subscriptions sales orders that fall under the recurring plan. Clicking the button leads to a tabled list view, where each row hyperlinks to a respective subscriptions sales order.

- 

Subscription Items: lists all the individual recurring subscription services that are active, in an itemized fashion.Subscription and Customer values will repeat if the customer ordered multiple subscriptions on the same sales order.

## Product form configuration[](#product-form-configuration)

With recurring plans set up, create a subscription product by navigating to Subscriptions app ‣ Products ‣ Products, and click either an existing product to edit, or make a new one by clicking New to open up the subscription product’s form.

Note

 By default, the Subscriptions option is already enabled, prompting Odoo to recognize it as a subscription product. Be sure to leave the Subscriptions and Sales options enabled.

On the product form, configure the following items in the General Information tab so the subscription product will function correctly:

- 

Product type: this value is typically set to a Service, however other product types may be used depending on the purpose of the subscription (e.g., physical product box subscriptions, eLearning course with supplemental physical goods, etc.).

- 

[Invoicing policy](sales/invoicing/invoicing_policy.html): set this value to when the customer should be charged for their subscription.

- 

Unit of Measure: how the product should be counted in Odoo, for stock purposes. For most subscriptions, the UoM will be Units.

- 

Sales Price: enter the recurring cost of the subscription that the customer will pay per recurrence period.

Important

 When creating a subscription for a physical good, selecting the wrong Invoicing Policy will lead to errors when creating invoices. Physical products must be set to Ordered quantities.

Optionally set up information on the[ Attributes & Variants](sales/products_prices/products/variants.html)tab if the subscription contains multiple choices for customers (i.e. food delivery, tailored fashion boxes, etc.).

In the Recurring Prices tab, clarify the pricing options for the subscription. For each option available, click Add a price rule to add a new row.

Tip

 Longer time Recurring Plan time periods are typically incentivized with cost savings. Consider dropping the total Recurring Price values to offer customers a discount while supporting the business’s financial runway.

Last, if the subscription is meant to be sold on the** eCommerce** website, click the** Go To Website smart button and in the product page header, click the gray slider from Unpublished to the green Published status.

## Create a subscriptions quotation[](#create-a-subscriptions-quotation)

Manually create a new customer subscription by navigating to either the Sales or Subscriptions app dashboards, and then clicking New.

Note

 Products that have been marked as Subscriptions on their product forms, and are also sold on the** eCommerce** website will* automatically* create and confirm subscription quotations in the backend of Odoo.

Important

 Sales orders with a defined recurring plan automatically become subscriptions.

On the quotation form, fill in the necessary fields such as Customer and Recurring Plan, as well as the Order Lines tab.

Optionally, specify a:

- 

[Quotation Template](sales/sales_quotations/quote_template.html), if one is readily available to help populate the form fields.

- 

Expiration date, to indicate when the subscription offer is no longer valid.

Tip

 Expiration dates pair well with[ discounts](sales/products_prices/prices/discounts.html)to incentivize faster purchases, since the discount will expire with the quotation if it’s not turned into a sales order within the specified date range.

- 

[Pricelist](sales/products_prices/prices/pricing.html), if one is available and appropriate to use (i.e., summer sale discount, VIP customer, etc.).

- 

Payment Terms, to set a specified time window for when the subscription must be paid. This is not to be confused for when the quotation is* confirmed* and becomes a sales order, to where, payment may then be obtained immediately or within a certain amount of days, weeks, months, etc.

Tip

 Define different invoice and delivery addresses by enabling the[ Customer Addresses](../finance/accounting/customer_invoices/customer_addresses.html)feature.

## Confirmation[](#confirmation)

Send the quotation to the customer for confirmation by clicking on Send By Email, or confirm it immediately by clicking on Confirm.

Tip

 Click on Preview to preview the customer portal where the customer can view their quotation, sign and pay it, and communicate with you.

If an Online signature or Online payment is required to confirm the quotation, set the checkboxes next to either (or both) of these labels in the Other Info tab, under the SALES section.

See also

- 

[ Online payments](../finance/accounting/payments/online.html)

- 

[Payment providers and payment methods](../finance/payment_providers.html)

- [Subscriptions in the eCommerce shop](subscriptions/ecommerce.html)
- [Upsell subscriptions](subscriptions/upselling.html)
- [Renew subscriptions](subscriptions/renewals.html)
- [Close subscriptions](subscriptions/closing.html)
- [Scheduled actions](subscriptions/scheduled_actions.html)
- [Subscription reports](subscriptions/reports.html)
- [Subscriptions and automatic payments](subscriptions/automatic_payments.html)
- [Subscriptions with deliveries](subscriptions/subscriptions_deliveries.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/subscriptions.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](subscriptions/ecommerce.html)|
- [previous](point_of_sale/reporting.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Sales](../sales.html)»
- [Subscriptions]()