> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/payments/pay_sepa.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/payments/pay_sepa.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/payments/pay_sepa.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/payments/pay_sepa.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/payments/pay_sepa.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/payments/pay_sepa.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/payments/pay_sepa.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/payments/pay_sepa.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/payments/pay_sepa.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/payments/pay_sepa.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/payments/pay_sepa.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/payments/pay_sepa.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/payments/pay_sepa.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/payments/pay_sepa.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/payments/pay_sepa.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/payments/pay_sepa.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/payments/pay_sepa.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/payments/pay_sepa.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/payments/pay_sepa.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/payments/pay_sepa.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/payments/pay_sepa.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](pay_checks.html)|
- [previous](follow_up.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Payments](../payments.html)»
- [Pay with SEPA]()

# Pay with SEPA[](#pay-with-sepa)

SEPA, the Single Euro Payments Area, is a payment-integration initiative of the European Union to simplify bank transfers denominated in euros. SEPA allows you to send payment orders to your bank to automate bank wire transfers.

SEPA is supported by the banks of the 27 EU member states, as well as:

EFTA countries:

- 

Iceland;

- 

Liechtenstein;

- 

Norway;

- 

Switzerland.

Non-EEA SEPA countries:

- 

Andorra;

- 

Monaco;

- 

San Marino;

- 

United Kingdom;

- 

Vatican City State.

Non-EEA territories:

- 

Saint-Pierre-et-Miquelon;

- 

Guernsey;

- 

Jersey;

- 

Isle of Man.

When paying a bill in Odoo, you can select SEPA mandates as a payment option. At the end of the day, you can generate the SEPA file containing all bank wire transfers and upload it to your online banking interface to process the payments.

By default, the file follows the SEPA Credit Transfer**‘pain.001.001.03’**specifications. This is a well-defined standard among banks. However, for Swiss and German companies, other formats are used**‘pain.001.001.03.ch.02’**for Switzerland and**‘pain.001.003.03’**for Germany.

Once the payments are processed by your bank, you can directly import the account statement in Odoo. The bank reconciliation process will seamlessly match the SEPA orders you sent to your bank with actual bank statements.

## Configuration[](#configuration)

### Activate SEPA Credit Transfer (SCT)[](#activate-sepa-credit-transfer-sct)

To pay suppliers with SEPA, you must activate the** SEPA Credit Transfer** setting. To do so, go to Accounting ‣ Configuration ‣ Settings ‣ Vendor Payments: SEPA Credit Transfer (SCT). By activating the setting and filling out your company data, you will be able to use the SCT option when paying your vendor.

Note

 According to the localization package installed, the** SEPA Direct Debit** and** SEPA Credit Transfer** modules may be installed by default. If not, they need to be[ installed](../../../general/apps_modules.html#general-install).

### Activate SEPA payment methods on banks[](#activate-sepa-payment-methods-on-banks)

From the accounting dashboard, click on the drop-down menu (⋮) on your bank journal and select Configuration. Click the Outgoing Payments tab, and, if not already present, add SEPA Credit Transfer under Payment Method.

Make sure to specify the IBAN account number (domestic account numbers do not work with SEPA) and the BIC (bank identifier code) in the Journal Entries tab.

### Registering payments[](#registering-payments)

You can register any vendor payments made with SEPA. To do so, go to Accounting ‣ Vendors ‣ Payments. When creating your payment, select SEPA Credit Transfer as the Payment Method.

The first time you pay a vendor with SEPA, you have to fill in the Recipient Bank Account field with the bank name, IBAN, and BIC (Bank Identifier Code). Odoo automatically verifies if the IBAN format is respected.

For future payments to this vendor, Odoo will automatically suggest you the bank account, but it remains possible to select a new one.

Once your payment is registered, do not forget to confirm it. You can also pay vendor bills from the bill directly using the Register Payment button at the top of a vendor bill. The form is the same, but the payment is directly linked to the bill and will be automatically reconciled with it.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/payments/pay_sepa.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](pay_checks.html)|
- [previous](follow_up.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Payments](../payments.html)»
- [Pay with SEPA]()