> Source: https://www.odoo.com/documentation/19.0/applications/finance/payment_providers/worldline.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/payment_providers/worldline.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/payment_providers/worldline.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/payment_providers/worldline.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/payment_providers/worldline.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/payment_providers/worldline.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/payment_providers/worldline.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/payment_providers/worldline.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/payment_providers/worldline.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/payment_providers/worldline.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/payment_providers/worldline.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/payment_providers/worldline.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/payment_providers/worldline.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/payment_providers/worldline.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/payment_providers/worldline.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/payment_providers/worldline.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/payment_providers/worldline.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/payment_providers/worldline.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/payment_providers/worldline.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/payment_providers/worldline.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/payment_providers/worldline.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](xendit.html)|
- [previous](stripe.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Online payments](../payment_providers.html)»
- [Worldline]()

# Worldline[](#worldline)

[Worldline](https://worldline.com/)is a France-based company and the world’s fourth largest payment provider.

## Settings in Worldline[](#settings-in-worldline)

### Create an API user[](#create-an-api-user)

It is recommended to set up an** API user** to create transactions from Odoo to ensure that your Worldline configuration remains safe even if credentials are compromised. Additionally, API users do not require frequent password updates like regular accounts.

To create an** API user**, proceed as follows:

- 

Log into your[ Worldline Merchant Portal](https://merchant-portal.worldline-solutions.com/), click the**(menu) icon, and select Back Office.

- 

Go to Configuration ‣ Users and click on New User.

- 

Configure the following fields:

  - 

Specify a UserID,User’s name,E-mail address, and Timezone of your choice.

  - 

Set the Profile field to Admin.

  - 

Enable Special user for API.

Tip

- 

 If you have already set up a user, make sure it is activated without any error.

- 

To test the payment flow with Worldline, use their[ test environment](https://merchant-portal.preprod.worldline-solutions.com/)together with the[ test mode](../payment_providers.html#payment-providers-test-mode).

### Set up Worldline for Odoo[](#set-up-worldline-for-odoo)

Worldline must now be configured to accept payments from Odoo.

- 

From your merchant portal, go to Developer ‣ Payment API and click on Generate API key. Copy the API key ID and the Secret API key and save them for[ later](#wordline-odoo-configuration).

- 

Go to Developer ‣ Webhooks and click on Generate webhook keys. Copy the Webhook ID and the associated Secret webhook key and save them for[ later](#wordline-odoo-configuration).

- Click Add webhook endpoint, enter your Odoo database’s URL followed by`/payment/worldline/webhook` in the Endpoint url field, and Confirm.
For example:`https://example.odoo.com/payment/worldline/webhook`.

## Settings in Odoo[](#settings-in-odoo)

To set up Worldline in Odoo:

- 

[Navigate to the payment provider Worldline](../payment_providers.html#payment-providers-add-new)and change its state to Enabled.

- 

In the Credentials tab, enter the PSPID of your Worldline account and fill in the API Key,API Secret,Webhook Key, and Webhook Secret with the values you saved at the step[ Set up Worldline for Odoo](#worldline-set-up).

- 

Configure the rest of the options to your liking.

See also

[ Online payments](../payment_providers.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/payment_providers/worldline.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](xendit.html)|
- [previous](stripe.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Online payments](../payment_providers.html)»
- [Worldline]()