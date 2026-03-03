> Source: https://www.odoo.com/documentation/19.0/applications/general/companies.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/general/companies.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/general/companies.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/general/companies.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/general/companies.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/general/companies.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/general/companies.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/general/companies.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/general/companies.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/general/companies.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/general/companies.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/general/companies.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/general/companies.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/general/companies.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/general/companies.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/general/companies.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/general/companies.html)

- [Master](https://www.odoo.com/documentation/master/applications/general/companies.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/general/companies.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/general/companies.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/general/companies.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](companies/multi_company.html)|
- [previous](users/ldap.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [General settings](../general.html)»
- [Companies]()

# Companies[](#companies)

In Odoo, a company is an individual business entity that operates independently, with its own legal identity, financial records, and specific operational settings.

See also

- 

[ Branches](#general-companies-branches)

- 

[Multi-company](companies/multi_company.html)

## Configuration[](#configuration)

To set up a company, follow these steps:

- 

[Configure the company details](#general-companies-company).

- 

[Manage users and their access rights](#general-companies-users).

- 

[Customize the document layout](#general-companies-document-layout).

### Company[](#company)

To create a company, open the Settings app, navigate to the Companies section, and click** Manage Companies. In the Companies list view, click New and configure the following fields:

- 

Company Name

- 

 Address

- 

 Tax ID: tax identification number.

- 

LEI: legal entity identifier.

- 

Company ID: company’s registry number, if different from Tax ID

- 

[ Currency](../finance/accounting/get_started/multi_currency.html#multi-currency-config-main-currency)

- 

Phone and Mobile

- 

 Email

- 

 Website

- 

 Email Domain

- 

 Color

 Upload the company’s logo and Save.

Note

- 

 Alternatively, it is possible to create a company by going to Settings ‣ Users & Companies ‣ Companies.

- 

The company’s General information may vary based on the[ fiscal localization](../finance/fiscal_localizations.html).

### Users[](#users)

After setting up a company, add[ users](users.html)and configure their[ access](users.html#users-add-individual)and[ access rights](users/access_rights.html).

See also

[ Users in multi-company environment](users.html#users-multi-companies)

### Document layout[](#document-layout)

Configure the[ default layout](../studio/pdf_reports.html#studio-pdf-reports-default-layout)for all company documents.

## Branches[](#branches)

Branches represent subdivisions within a company, such as regional offices or departments, that operate under a common parent company. They support hierarchical company structures through[ configurable settings](#general-companies-branches-configuration), enabling[ comprehensive or branch-specific views](#general-companies-branches-consolidated-view)with flexible[ access control](#general-companies-branches-user-access),[entity-specific or shared record visibility](#general-companies-branches-shared-records), and customizable[ reporting](#general-companies-branches-reporting).

Note

 Independent subsidiaries should be created as additional companies, not branches.

See also

- 

[ Multi-company](companies/multi_company.html)

- 

[Branch accounting](../finance/accounting.html#accounting-branches)

### Configuration[](#general-companies-branches-configuration)

Each branch is linked to its parent company but may contain different or specific information, such as its address or logo. A branch can be a parent company of branches at a lower level to create a multi-level architecture.

Important

- 

 Clarify the company’s structure and hierarchy before creating companies and branches in Odoo. A company defined as a parent cannot be converted into a branch later, as doing so may result in[ access rights](users/access_rights.html)issues.

- 

Always create the parent company first.

To create a branch, follow these steps in the Settings app:

- 

Navigate to the Companies section, click** Manage Companies, or go to Settings ‣ Users & Companies ‣ Companies.

- 

In the Companies list view, open the desired parent company form.

- 

In the Branches tab, click Add a line and fill in the[ General Information](#general-companies-company)fields in the Create Branches window.

To create branches from a branch and create a multi-level architecture, click Add a line in the new branch’s Branches tab.

Tip

 Activate the[ developer mode](developer_mode.html#developer-mode)to set[ social media accounts](../marketing/social_marketing.html)and company-specific[ email](email_communication.html)system parameters.

Warning

 Adding a branch to a company enables[ multi-company](companies/multi_company.html)functions.

### Comprehensive or branch-specific view[](#comprehensive-or-branch-specific-view)

Note

 Selecting the parent company automatically links all its branches, while selecting a branch connects to that branch only. To switch between them, use the[ company selector](companies/multi_company.html#general-multi-company-company-selector).

All configurations, except for[ accounting](../finance/accounting.html#accounting-branches)settings inherited from the parent company, must be set individually per branch. This allows for branch-specific setups such as[ loyalty programs](../sales/point_of_sale/pricing/loyalty.html),[price lists](../sales/point_of_sale/pricing/pricelists.html), or[ inventory locations](../inventory_and_mrp/inventory/warehouses_storage/inventory_management/use_locations.html).

#### User access[](#user-access)

Like in a multi-company environment, parent companies and branches support flexible[ user access](users.html#users-multi-companies)control and[ access rights](users/access_rights.html). User access can be granted or restricted at the parent company level, the branch level, or both. For example, a user can be limited to a specific branch, while an administrator with access to the parent company can manage all associated branches.

#### Shared records[](#shared-records)

In Odoo, some records are, by default, either specific to a single entity or shared across the parent company and all its branches.

When creating a quotation, invoice, or vendor bill, the active company or branch is automatically selected and displayed in the Company field. If the active company is the parent company or one of its branches, then records specifically linked to that entity are accessible only within that entity and will only be visible when the company or branch is selected using the[ company selector](companies/multi_company.html#general-multi-company-company-selector).

In contrast, some records, such as[ products or contacts](companies/multi_company.html#general-multi-company-shared-and-unshared-records), are not tied to any particular entity and are shared by default across the parent company and all its branches. However, they can be restricted to a single entity by setting the appropriate value in the Company field, if needed.

See also

[ Branches accounting](../finance/accounting.html#accounting-branches)

#### Reporting[](#reporting)

All[ reports](../finance/accounting/reporting.html)can be generated for the parent company alone or with its branches, based on[ user access](companies/multi_company.html#general-multi-company-user-access).

- [Multi-company](companies/multi_company.html)
- [Digest emails](companies/digest_emails.html)
- [Email templates](companies/email_template.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/general/companies.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](companies/multi_company.html)|
- [previous](users/ldap.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [General settings](../general.html)»
- [Companies]()