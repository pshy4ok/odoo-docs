> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/payments/pay_checks.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/payments/pay_checks.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/payments/pay_checks.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/payments/pay_checks.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/payments/pay_checks.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/payments/pay_checks.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/payments/pay_checks.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/payments/pay_checks.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/payments/pay_checks.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/payments/pay_checks.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/payments/pay_checks.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/payments/pay_checks.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/payments/pay_checks.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/payments/pay_checks.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/payments/pay_checks.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/payments/pay_checks.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/payments/pay_checks.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/payments/pay_checks.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/payments/pay_checks.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/payments/pay_checks.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/payments/pay_checks.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](forecast.html)|
- [previous](pay_sepa.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Payments](../payments.html)»
- [Pay by checks]()

# Pay by checks[](#pay-by-checks)

Once you decide to pay a supplier bill, you can select to pay by check. You can then print all the payments registered by check. Finally, the bank reconciliation process will match the checks you sent to suppliers with actual bank statements.

## Configuration[](#configuration)

### Activate checks payment methods[](#activate-checks-payment-methods)

To activate the checks payment method, go to Accounting ‣ Configuration ‣ Settings, and scroll down to the Vendor Payments section. There, you can activate the payment method as well as set up the Check Layout.

Note

- 

 Once the Checks setting is activated, the** Checks** payment method is automatically set up in the Outgoing Payments tabs of** bank** journals.

- 

Some countries require specific modules to print checks; such modules may be installed by default. For instance, the U.S. Checks Layout module is required to print U.S. checks.

## Compatible check stationery for printing checks[](#compatible-check-stationery-for-printing-checks)

### United States[](#united-states)

For the United States, Odoo supports by default the check formats of:

- 

**Quickbooks & Quicken**: check on top, stubs in the middle and bottom;

- 

**Peachtree**: check in the middle, stubs on top and bottom;

- 

**ADP**: check in the bottom, and stubs on the top.

## Pay a supplier bill with a check[](#pay-a-supplier-bill-with-a-check)

Paying a supplier with a check is done in three steps:

- 

registering a payment

- 

 printing checks in batch for all registered payments

- 

 reconciling bank statements

###  Register a payment by check[](#register-a-payment-by-check)

To register a payment, open any supplier bill from the menu Purchases ‣ Vendor Bills. Once the supplier bill is validated, you can register a payment. Set the Payment Method to Checks and validate the payment.

### Print checks[](#print-checks)

On your Accounting Dashboard in the Bank Journal, you can see the number of checks registered. By clicking on Checks to print you have got the possibility to print the reconciled checks.

To print all checks in batch, select all payments from the list view and click on Print.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/payments/pay_checks.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](forecast.html)|
- [previous](pay_sepa.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Payments](../payments.html)»
- [Pay by checks]()