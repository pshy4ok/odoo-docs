> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/reporting/intrastat.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/reporting/intrastat.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/reporting/intrastat.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/reporting/intrastat.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/reporting/intrastat.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/reporting/intrastat.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/reporting/intrastat.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/reporting/intrastat.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/reporting/intrastat.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/reporting/intrastat.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/reporting/intrastat.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/reporting/intrastat.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/reporting/intrastat.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/reporting/intrastat.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/reporting/intrastat.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/reporting/intrastat.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/reporting/intrastat.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/reporting/intrastat.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/reporting/intrastat.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/reporting/intrastat.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/reporting/intrastat.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](data_inalterability.html)|
- [previous](budget.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Reporting](../reporting.html)»
- [Intrastat]()

# Intrastat[](#intrastat)

Intrastat is the data collection and statistics production system for goods traded among EU member states. It collects data on:

- 

Commercial transactions of goods for use, consumption, investment, or resale with ownership transfer;

- 

Goods movements without transfer of ownership (e.g., stock relocations or moves of goods before or after outsourced production or processing, and after maintenance or repair);

- 

Returns of goods.

Note

 Although the Intrastat system continues to be used, the term Intrastat is not used in the[ latest legislation](http://data.europa.eu/eli/reg/2019/2152/2022-01-01), referring instead to* intra-Union trade in goods statistics*.

See also

[ Eurostat Statistics Explained - Glossary: Intrastat](https://ec.europa.eu/eurostat/statistics-explained/index.php?title=Glossary:Intrastat)

## General configuration[](#general-configuration)

Enable the Intrastat report by going to Accounting ‣ Configuration ‣ Settings. Under the Customer Invoices section, tick Intrastat and then Save.

### Default transaction codes: invoice and refund[](#default-transaction-codes-invoice-and-refund)

You can set a default[ transaction code](#intrastat-transaction-code)for all newly created invoice and refund transactions. Under Accounting ‣ Configuration ‣ Settings, select a Default invoice transaction code and/or a Default refund transaction code and then Save. The code will be set automatically on all respective invoice lines.

### Region code[](#region-code)

The region code is** only used by Belgian companies**. Under Accounting ‣ Configuration ‣ Settings, select the Company Intrastat Region where the company is located and then Save.

Tip

 If your warehouses are located in more than one region, you can define the region code at the level of each warehouse instead. To do so, go to Inventory ‣ Configuration ‣ Warehouses, select a warehouse, set its Intrastat region, and then Save.

## Product configuration[](#product-configuration)

All products must be properly configured to be included in the Intrastat report.

### Commodity code[](#commodity-code)

Commodity codes are internationally recognized reference numbers used to classify goods depending on their** nature**. Intrastat uses the[ Combined Nomenclature](https://taxation-customs.ec.europa.eu/customs-4/calculation-customs-duties/customs-tariff/combined-nomenclature_en).

To add a commodity code, go to Accounting ‣ Customers ‣ Products and select a product. Under the Accounting tab, set the product’s Commodity Code.

See also

[ National Bank of Belgium - Intrastat commodity codes](https://www.nbb.be/en/statistics/foreign-trade/nomenclature-and-codes)

### Quantity: weight and supplementary unit[](#quantity-weight-and-supplementary-unit)

Depending on the nature of the goods, it is necessary to specify either the product’s weight in kilos (without packaging) or the product’s supplementary unit, such as square meter (`m2`), number of items (`p/st`), liter (`l`), or gram (`g`).

To add a product’s weight or supplementary unit, go to Accounting ‣ Customers ‣ Products and select a product. Under the Accounting tab, depending on the commodity code set, either fill in the product Weight or its Supplementary Units.

### Country of origin[](#country-of-origin)

To add the product’s country of origin, go to Accounting ‣ Customers ‣ Products and select a product. Under the Accounting tab, set the Country of Origin.

## Invoices and bills configuration[](#invoices-and-bills-configuration)

Once products are properly configured, several settings must be configured on the invoices and bills you create.

### Transaction code[](#transaction-code)

Transaction codes are used to identify a transaction’s nature.[Default transaction codes](#intrastat-default-transaction-codes)can be set for invoice and refund transactions.

To set a transaction code on an invoice line, create an invoice or a bill, click the columns selection button, tick Intrastat, and use the newly-added Intrastat column to select a transaction code.

See also

[ National Bank of Belgium - Intrastat: Nature of transactions from January 2022](https://www.nbb.be/doc/dd/onegate/data/new_natures_of_transaction_2022_en.pdf)

### Partner country[](#partner-country)

The partner country represents the vendor’s country for bills and the customer’s country for invoices. It is automatically filled in using the country set in the contact’s Country field.

To edit the partner country manually, create an invoice or a bill, click the Other Info tab, and select the Intrastat Country.

### Transport code[](#transport-code)

The transport code identifies the presumed** mode of transport** used to send the goods (arrival or dispatch).

To add the transport code, create an invoice or a bill, go to the Other info tab, and select the Intrastat Transport Mode.

### Value of the goods[](#value-of-the-goods)

The value of a good is the untaxed Subtotal(Price multiplied by Quantity) of an invoice line.

## Partner configuration[](#partner-configuration)

Two fields from the partner’s contact form are used with Intrastat:VAT and Country. The country can be[ manually set](#intrastat-partner-country)on the invoice or bill.

## Generate the Intrastat report[](#generate-the-intrastat-report)

Generate the report by going to Accounting ‣ Reporting ‣ Audit Reports: Intrastat Report. It is automatically computed based on the[ default configuration](#intrastat-general-configuration)and the information found on the[ products](#intrastat-product-configuration),[invoices and bills](#intrastat-invoice-bill-configuration), and[ partners](#intrastat-partner).

Export the report as a PDF, XLSX, or XML file to post it to your legal administration.

Each report line refers to a single invoice line and contains the following information:

- 

Invoice or bill reference number;

- 

System, which is a code automatically generated depending on whether the document is an invoice (dispatch) or a bill (arrival);

- 

[Country](#intrastat-partner-country), which is the vendor’s country for arrivals and the customer’s country for dispatches;

- 

[Transaction Code](#intrastat-transaction-code);

- 

(If your company is located in Belgium)[Region Code](#intrastat-region-code);

- 

[Commodity Code](#intrastat-commodity-code);

- 

[Origin Country](#intrastat-origin-country);

- 

[Partner VAT](#intrastat-partner);

- 

[Transport Code](#intrastat-transport-code);

- 

[Incoterm Code](../customer_invoices/incoterms.html);

- 

[Weight](#intrastat-quantity);

- 

[Supplementary Units](#intrastat-quantity); and

- 

[ Value](#intrastat-value), which is always expressed in euros even if the original invoice or bill used another currency.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/reporting/intrastat.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](data_inalterability.html)|
- [previous](budget.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Reporting](../reporting.html)»
- [Intrastat]()