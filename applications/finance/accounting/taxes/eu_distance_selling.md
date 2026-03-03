> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/taxes/eu_distance_selling.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/taxes/eu_distance_selling.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/taxes/eu_distance_selling.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/taxes/eu_distance_selling.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/taxes/eu_distance_selling.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/taxes/eu_distance_selling.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/taxes/eu_distance_selling.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/taxes/eu_distance_selling.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/taxes/eu_distance_selling.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/taxes/eu_distance_selling.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/taxes/eu_distance_selling.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/taxes/eu_distance_selling.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/taxes/eu_distance_selling.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/taxes/eu_distance_selling.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/taxes/eu_distance_selling.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/taxes/eu_distance_selling.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/taxes/eu_distance_selling.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/taxes/eu_distance_selling.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/taxes/eu_distance_selling.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/taxes/eu_distance_selling.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/taxes/eu_distance_selling.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](B2B_B2C.html)|
- [previous](avatax/avalara_portal.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Taxes](../taxes.html)»
- [EU intra-community distance selling]()

# EU intra-community distance selling[](#eu-intra-community-distance-selling)

EU intra-community distance selling involves the cross-border trade of goods and services from vendors registered for VAT purposes to individuals (B2C) located in a European Union member state. The transaction is conducted remotely, typically through online platforms, mail orders, telephone, or other means of communication.

EU intra-community distance selling is subject to specific VAT rules and regulations. The vendor must charge VAT per the VAT rate applicable in the buyer’s country.

Note

 This remains applicable even if the vendor is located outside of the European Union.

## Configuration[](#configuration)

The** EU Intra-community Distance Selling** feature helps you comply with this regulation by creating and configuring new** fiscal positions** and** taxes** based on your company’s country. To enable it, go to Accounting ‣ Configuration ‣ Settings ‣ Taxes, tick EU Intra-community Distance Selling, and Save.

Tip

 Whenever you add or modify taxes, you can automatically update your fiscal positions. To do so, go to Accounting/Invoicing ‣ Settings ‣ Taxes ‣ EU Intra-community Distance Selling and click on the Refresh tax mapping.

Note

 We highly recommend checking that the proposed mapping is suitable for the products and services you sell before using it.

See also

- 

[ Taxes](../taxes.html)

- 

[Fiscal localizations](../../fiscal_localizations.html)

- 

[Fiscal positions (tax and account mapping)](fiscal_positions.html)

## One-Stop Shop (OSS)[](#one-stop-shop-oss)

The OSS system introduced by the European Union simplifies VAT collection for** cross-border** sales of goods and services. It primarily applies to business-to-consumer**(B2C)**cases. With the OSS, businesses can register for VAT in their home country and use a single online portal to handle VAT obligations for their sales within the EU. There are** two primary schemes**: the** Union OSS** scheme for cross-border services and the** Import OSS** scheme for goods valued at or below €150.

### Reports[](#reports)

To generate** OSS sales** or** OSS imports** reports and submit them onto the OSS portal, go to Accounting ‣ Reporting ‣ Tax Report, click Report: Generic Tax report, and select either OSS Sales or OSS Imports. Once selected, click on PDF,XLSX, or XML in the top-left corner. This generates the currently-opened report in the selected format. Once generated, log into the platform of your competent federal authority to submit it onto the OSS portal.

See also

- 

[ European Commission: OSS | Taxation and Customs Union](https://ec.europa.eu/taxation_customs/business/vat/oss_en)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/taxes/eu_distance_selling.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](B2B_B2C.html)|
- [previous](avatax/avalara_portal.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Taxes](../taxes.html)»
- [EU intra-community distance selling]()