> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/payment_methods/customer_credit.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/payment_methods/customer_credit.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/payment_methods/customer_credit.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/payment_methods/customer_credit.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/payment_methods/customer_credit.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/payment_methods/customer_credit.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/payment_methods/customer_credit.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/payment_methods/customer_credit.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/payment_methods/customer_credit.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/payment_methods/customer_credit.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/payment_methods/customer_credit.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/payment_methods/customer_credit.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/payment_methods/customer_credit.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/payment_methods/customer_credit.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/payment_methods/customer_credit.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/payment_methods/customer_credit.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/payment_methods/customer_credit.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/payment_methods/customer_credit.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/payment_methods/customer_credit.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/payment_methods/customer_credit.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/payment_methods/customer_credit.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](qr_code_payment.html)|
- [previous](cash_machines/glory.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Point of Sale](../../point_of_sale.html)»
- [Payment methods](../payment_methods.html)»
- [Customer account]()

# Customer account[](#customer-account)

The** Customer account** feature allows customers to use their account to make purchases. They can deposit money for future purchases or select their account as a[ payment method](../payment_methods.html)to purchase items on credit and[ settle the debt later](#pos-settle-debt)through a point-of-sale transaction or via an issued invoice.

## Configuration[](#configuration)

To allow customers to pay using their customer account,[create a payment method](../payment_methods.html)and configure it as follows:

- 

Enable Identify Customer to force the[ selection of a customer](../use.html#pos-use-customers)to allow using this payment method.

- 

Keep the Journal field blank to use the customer’s receivable account.

- 

Select the points of sale where this payment method is available in the Point of Sale field.

Note

 Set a maximum sales credit to prevent customers from exceeding a defined credit limit. Once the maximum credit amount is reached, the selected customer button turns orange and a**(warning sign) icon appears next to the customer’s name as a warning. However, this warning does** not** prevent a sale from proceeding.

See also

- 

[ Payments](../../../finance/accounting/payments.html)

- 

[Chart of accounts](../../../finance/accounting/get_started/chart_of_accounts.html)

## Payment process[](#payment-process)

### Deposit money[](#deposit-money)

To deposit money to the customer account from the POS interface:

- 

Click Customer and locate the desired customer in the list.

- 

Click the**(hamburger menu) icon, then select Deposit money.

- 

Choose the payment method.

- 

When redirected to the payment screen, enter the amount to deposit using the keypad.

- 

Validate the transaction.

- 

Click Yes on the popup window to confirm.

### Customer account as payment method[](#customer-account-as-payment-method)

To use the customer account as a payment method for a purchase from the POS payment screen:

- 

Select the payment method[ created for the customer account](#pos-payment-method-configuration).

- 

Click** Customer to open the customer list and select the customer.

- 

Click the Invoice button.

- 

Validate the purchase.

Important

 To effectively monitor and manage the customer’s unpaid debt, either[ create an invoice](../use/pos_invoices.html)for the order or install the[ Accounting application](../../../finance/accounting.html).

## Debt tracking[](#debt-tracking)

When a customer pays using their customer account, the purchase amount is recorded as debt until it is paid off. To keep track of a customer’s debt, consult their customer statement in the backend or their customer profile from the POS register.

To access the Customer Statement report, go to Point of Sale ‣ Orders ‣ Customers, select a customer to open their form, and click the Customer Statements smart button.

To view the total amount due or deposited by a customer from the POS register, access the customer list by clicking Customer and search for the desired customer; the amount due or deposited is displayed next to their name.

See also

[ Follow-up on invoices](../../../finance/accounting/payments/follow_up.html)

Note

 When a customer is related to a company, the customer statement report might be related to the company itself, and not the customer.

## Due amount settlement[](#due-amount-settlement)

To settle a customer’s due amount,[register the payment from the invoice](../../../finance/accounting/payments.html#accounting-payments-from-invoice-bill)or, from the POS interface, follow these steps:

- 

Click Customer and search for the desired customer in the list.

- 

Click the**(hamburger menu) icon next to the customer’s name.

- 

Select Settle orders or Settle invoices.

- 

Select the orders or invoices to settle.

- 

Click Payment and select the relevant payment method.

- 

Click Validate.

- 

Click Yes on the popup window to confirm the deposit of the payment received from the customer.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/payment_methods/customer_credit.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](qr_code_payment.html)|
- [previous](cash_machines/glory.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Point of Sale](../../point_of_sale.html)»
- [Payment methods](../payment_methods.html)»
- [Customer account]()