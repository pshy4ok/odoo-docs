> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/reporting/silverfin.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/reporting/silverfin.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/reporting/silverfin.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/reporting/silverfin.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/reporting/silverfin.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/reporting/silverfin.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/reporting/silverfin.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/reporting/silverfin.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/reporting/silverfin.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/reporting/silverfin.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/reporting/silverfin.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/reporting/silverfin.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/reporting/silverfin.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/reporting/silverfin.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/reporting/silverfin.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/reporting/silverfin.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/reporting/silverfin.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/reporting/silverfin.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/reporting/silverfin.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/reporting/silverfin.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/reporting/silverfin.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](customize.html)|
- [previous](data_inalterability.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Reporting](../reporting.html)»
- [Silverfin integration]()

# Silverfin integration[](#silverfin-integration)

[Silverfin](https://www.silverfin.com)is a third-party service provider that offers a cloud platform for accountants.

Odoo and Silverfin provide an integration to automate the synchronization of data.

## Configuration[](#configuration)

To configure this integration, you need to input the following data into your Silverfin account:

- 

user’s email address

- 

[ Odoo API key](#silverfin-api-key)

- 

URL of the Odoo database

- 

 name of your Odoo database

###  Odoo API key[](#odoo-api-key)

You can create Odoo external API keys either[ for a single database](#silverfin-api-singledb)(hosting: Odoo Online, On-premise, and Odoo.sh) or[ for all databases managed by a single user](#silverfin-api-multipledb)(hosting: Odoo Online).

Important

- 

 These API keys are personal and provide full access to your user account. Store it securely.

- 

You can copy the API key only at its creation. It is not possible to retrieve it later.

- 

If you need it again, create a new API key (and delete the old one).

See also

[ External JSON-2 API](../../../../developer/reference/external_api.html)

#### Per database[](#per-database)

To add an API key to a** single** database, connect to the database, enable the[ developer mode](../../../general/developer_mode.html#developer-mode), click on the user menu, and then My Profile/Preferences. Under the Account Security tab, click on New API Key, confirm your password, give a descriptive name to your new key, and copy the API key.

See also

[ API Keys](../../../../developer/reference/external_rpc_api.html#api-external-api-keys)

#### For all databases (fiduciaries)[](#for-all-databases-fiduciaries)

To add an API key to** all** databases managed by a single user at the same time**(the easiest method for fiduciaries)**, navigate to[ Odoo’s website](https://www.odoo.com)and sign in with your administrator account. Next, open[ your account security settings in developer mode](https://www.odoo.com/my/security?debug=1), click on New API Key, confirm your password, give a descriptive name to your new key, and copy the new API key.

Tip

 Open the[ database manager](https://www.odoo.com/my/databases)to view all databases that will be linked to the single API key.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/reporting/silverfin.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](customize.html)|
- [previous](data_inalterability.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Reporting](../reporting.html)»
- [Silverfin integration]()