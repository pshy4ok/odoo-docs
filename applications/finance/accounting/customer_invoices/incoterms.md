> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/customer_invoices/incoterms.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/customer_invoices/incoterms.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/customer_invoices/incoterms.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/customer_invoices/incoterms.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/customer_invoices/incoterms.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/customer_invoices/incoterms.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/customer_invoices/incoterms.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/customer_invoices/incoterms.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/customer_invoices/incoterms.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/customer_invoices/incoterms.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/customer_invoices/incoterms.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/customer_invoices/incoterms.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/customer_invoices/incoterms.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/customer_invoices/incoterms.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/customer_invoices/incoterms.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/customer_invoices/incoterms.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/customer_invoices/incoterms.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/customer_invoices/incoterms.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/customer_invoices/incoterms.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/customer_invoices/incoterms.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/customer_invoices/incoterms.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../vendor_bills.html)|
- [previous](epc_qr_code.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Customer invoices](../customer_invoices.html)»
- [Incoterms]()

# Incoterms[](#incoterms)

Incoterms are standardized trade terms used in international transactions to define the rights and responsibilities of buyers and sellers. They establish the obligations related to the delivery of goods, the transfer of risks, and the distribution of costs between the parties involved. Incoterms specify important details, such as the point at which the risk and costs transfer from the seller to the buyer, the responsibility for transportation, insurance, customs clearance, and other relevant aspects of the transaction.

Note

 By default, all 11 Incoterms are available in Odoo:

- 

**EXW**: Ex works

- 

** FCA**: Free carrier

- 

** FAS**: Free alongside ship

- 

** FOB**: Free on board

- 

** CFR**: Cost and freight

- 

** CIF**: Cost, insurance and freight

- 

** CPT**: Carriage paid to

- 

** CIP**: Carriage and insurance paid to

- 

** DPU**: Delivered at place unloaded

- 

** DAP**: Delivered at place

- 

** DDP**: Delivered duty paid

 See also

- 

[ Intrastat](../reporting/intrastat.html)

- 

[Customer invoices](../customer_invoices.html)

- 

[Vendor bills](../vendor_bills.html)

## Define an Incoterm[](#define-an-incoterm)

To define an Incoterm manually, create an invoice or bill, click the Other Info tab, and select the Incoterm.

### Incoterm location[](#incoterm-location)

A location relevant to the chosen Incoterm can be added to the invoice or bill under Other Info in the Incoterm Location field.

Example

 If the chosen Incoterm code is` CIF`(Cost, Insurance, Freight), the associated location might be the destination port where the goods will be delivered.

## Default Incoterm configuration[](#default-incoterm-configuration)

You can set a default Incoterm rule to** automatically** populate the Incoterm field on all newly created invoices and bills. Under Accounting/Invoicing ‣ Configuration ‣ Settings, scroll down to the Customer Invoices section, and select an Incoterm in the Default Incoterm field.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/customer_invoices/incoterms.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../vendor_bills.html)|
- [previous](epc_qr_code.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Customer invoices](../customer_invoices.html)»
- [Incoterms]()