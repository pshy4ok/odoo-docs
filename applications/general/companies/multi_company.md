> Source: https://www.odoo.com/documentation/19.0/applications/general/companies/multi_company.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/general/companies/multi_company.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/general/companies/multi_company.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/general/companies/multi_company.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/general/companies/multi_company.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/general/companies/multi_company.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/general/companies/multi_company.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/general/companies/multi_company.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/general/companies/multi_company.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/general/companies/multi_company.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/general/companies/multi_company.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/general/companies/multi_company.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/general/companies/multi_company.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/general/companies/multi_company.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/general/companies/multi_company.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/general/companies/multi_company.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/general/companies/multi_company.html)

- [Master](https://www.odoo.com/documentation/master/applications/general/companies/multi_company.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/general/companies/multi_company.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/general/companies/multi_company.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/general/companies/multi_company.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](digest_emails.html)|
- [previous](../companies.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [General settings](../../general.html)»
- [Companies](../companies.html)»
- [Multi-company]()

# Multi-company[](#multi-company)

See also

[ Branches](../companies.html#general-companies-branches)

In Odoo, multiple companies can be configured under one database. This allows some data to be shared among companies while maintaining some separation between entities.

A centralized management environment allows authorized users to select multiple companies simultaneously and set their specific warehouses, customers, equipment, and contacts. It also generates reports of aggregated figures without switching interfaces, facilitating daily tasks and enhancing the overall management process.

Warning

 Enabling multi-company functionality in an Odoo database on a* Standard* plan automatically triggers an upsell to the* Custom* plan. This does not apply to databases on the* One-App Free* plan.

- 

**For yearly or multi-year contracts**: An upsell order is created with a 30-day limit.

- 

**For monthly contracts**: The subscription automatically switches to the* Custom* plan and the new rate is applied when the next bill is generated.

For more information, refer to[ Odoo’s pricing page](https://www.odoo.com/pricing-plan)or contact your account manager.

## Configuration[](#configuration)

Open the Settings app, navigate to the Companies section, and click** Manage Companies. Then, click New and[ fill in the form with the company’s information](../companies.html#general-companies-company)or select an existing company to edit it.

Note

 Alternatively, it is possible to create a company by going to Settings ‣ Users & Companies ‣ Companies.

Tip

 To archive a company, follow these steps:

- 

In the Settings app, navigate to the Companies section and click** Manage Companies.

- 

In the Companies list view, select the company to be archived.

- 

Click the** Actions menu and select Archive.

- 

Click Archive to confirm.

## Multi-company environment[](#multi-company-environment)

In a multi-company environment, users are granted[ access to one or more companies](#general-multi-company-user-access), and[ data](#general-multi-company-shared-and-unshared-records)is created or modified based on its intended use within that structure.

### User access[](#user-access)

A multi-company environment allows flexible control over[ user access](../users.html#users-multi-companies)and[ access rights](../users/access_rights.html)that can be granted or restricted as needed.

### Company selector[](#company-selector)

To switch between (or select) multiple companies, follow these steps:

- 

Click the company selector in the top-right corner of the header menu.

- 

In the drop-down list, select the checkboxes next to the desired companies.

- 

The highlighted company indicates the current active environment.

- 

To switch to another company, click its name in the list of selected companies.

Example

 In the example below, the user can access six companies, two of which are selected. The current active company is* My Company (San Francisco)*.

### Shared and company-specific records[](#shared-and-company-specific-records)

Data, such as products, contacts, and equipment can either be shared across companies or restricted to a specific company by setting the Company field on the relevant records:

- 

either leave the field blank to make it accessible to all companies;

- 

or select the company to make it visible to users logged in to that specific company.

Records specifically linked to a particular company are accessible only within that entity. For instance, quotations, invoices, and vendor bills associated with a company are visible only when logged into that company, and the corresponding company is automatically selected by default and displayed in the Company field.

In a multi-company database, new products and contacts are shared across companies by default. To restrict them to a specific company, set the Company field on the record’s form.

## Inter-company transactions[](#inter-company-transactions)

The Inter-Company Transactions feature allows one company in the database to sell or purchase goods and services from another company within the same database. Depending on the configuration settings, counterpart documents for orders and invoices can be automatically generated and synchronized.

Warning

 To handle inter-company transactions correctly,[general](../../finance/accounting/get_started.html)and specific configurations must be set properly, including[ fiscal positions](../../finance/accounting/taxes/fiscal_positions.html)and[ localizations](../../finance/fiscal_localizations.html).

To activate inter-company transactions, select the relevant company in the[ company selector](#general-multi-company-company-selector), open the Settings app, navigate to the Companies section, enable Inter-Company Transactions, and Save. Then, select the option(s) to create a counterpart for the selected company:

- 

Generate Bills and Refunds: Generate a bill/refund when a company confirms an invoice/credit note for the selected company. To generate a validated bill/refund, select Create and validate.

- 

Generate Sales Orders: Generate a quotation (drafted sales order) when a sales order is confirmed for the selected company. To generate a validated sales order instead of a quotation, select Create and validate.

- 

Generate Purchase Orders: Generate a request for quotation (drafted purchase order) using the selected company warehouse in the Use Warehouse field when a purchase order is confirmed for the selected company. To generate a validated purchase order instead of a request for quotation, select Create and validate.

Note

 For inter-company transactions, the[ products must be shared](#general-multi-company-shared-and-unshared-records)among the involved companies.

Example

 Generate Bills and Refunds: when an invoice for Customer` JS Store US` is posted on` JS Store Belgium`, a vendor bill is automatically created in` JS Store US`.

Generate Sales Orders: when a sales order for Customer` JS Store US` is confirmed on` JS Store Belgium`, a purchase order on` JS Store US` is automatically created (and confirmed if the Create and validate option is selected).

See also

- 

[ Multi-company Guidelines](../../../developer/howtos/company.html)

- 

[Multi-currency system](../../finance/accounting/get_started/multi_currency.html)

## Use cases[](#use-cases)

### Multinational companies[](#multinational-companies)

A multinational retail chain operating in the United States and Canada must manage transactions in USD and CAD.

Since each country has its own tax laws and regulations, using Odoo’s multi-company feature is highly beneficial.

This setup allows for inter-company transactions, which is essential for managing cross-border inventory transfers. It also simplifies the sales process by enabling customers transactions in their local currency.

### Separate processes[](#separate-processes)

A small furniture company is launching a new product line that requires separate procurement, inventory, and manufacturing workflows. These new products differ significantly from the existing catalog. To manage this efficiently, the company is considering using the multi-company feature to manage the new line as a separate business entity.

However, creating a completely new company might add unnecessary complexity to the database. Instead, the company can leverage existing features such as[ analytic accounting](../../finance/accounting/reporting/analytic_accounting.html)and multiple warehouses to manage the new product line without complicating overall operations.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/general/companies/multi_company.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](digest_emails.html)|
- [previous](../companies.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [General settings](../../general.html)»
- [Companies](../companies.html)»
- [Multi-company]()