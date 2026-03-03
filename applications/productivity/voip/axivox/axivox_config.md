> Source: https://www.odoo.com/documentation/19.0/applications/productivity/voip/axivox/axivox_config.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/productivity/voip/axivox/axivox_config.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/productivity/voip/axivox/axivox_config.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/productivity/voip/axivox/axivox_config.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/productivity/voip/axivox/axivox_config.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/productivity/voip/axivox/axivox_config.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/productivity/voip/axivox/axivox_config.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/productivity/voip/axivox/axivox_config.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/productivity/voip/axivox/axivox_config.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/productivity/voip/axivox/axivox_config.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/productivity/voip/axivox/axivox_config.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/productivity/voip/axivox/axivox_config.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/productivity/voip/axivox/axivox_config.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/productivity/voip/axivox/axivox_config.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/productivity/voip/axivox/axivox_config.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/productivity/voip/axivox/axivox_config.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/productivity/voip/axivox/axivox_config.html)

- [Master](https://www.odoo.com/documentation/master/applications/productivity/voip/axivox/axivox_config.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/productivity/voip/axivox/axivox_config.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/productivity/voip/axivox/axivox_config.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/productivity/voip/axivox/axivox_config.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](manage_users.html)|
- [previous](../axivox.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Productivity](../../../productivity.html)»
- [Phone](../../voip.html)»
- [Axivox](../axivox.html)»
- [Odoo Phone with Axivox]()

# Odoo Phone with Axivox[](#odoo-phone-with-axivox)

[Axivox](https://www.axivox.com/)is a VoIP provider that can be set up to work with Odoo** Phone**. An Axivox account is required to use this service.

To use this service,[contact Axivox](https://www.axivox.com/en/contact)to open an account. Before doing so, verify that Axivox covers the company’s area, along with the areas the company’s users wish to call.

Important

 Before setting up an account with Axivox, verify the following requirements:

- 

The business phone numbers are portable to Axivox. Some providers may be unable to release the phone number due to local or regional guidelines.

- 

The locations of the company and its call recipients are covered by Axivox services. Axivox services are based in Europe, so international call performance may vary.

## Configuration[](#configuration)

To configure Axivox services in the Odoo database, first[ install](../../../general/apps_modules.html#general-install)the** Phone** app.

### View credentials in Axivox[](#view-credentials-in-axivox)

To view the necessary Axivox credentials, navigate to[ manage.axivox.com](https://manage.axivox.com/)and log in, then go to Users ‣ Edit. Click the** SIP Identifiers** tab to see the domain, SIP username, and SIP password.

### Add Axivox credentials[](#add-axivox-credentials)

After[ instaling](../../../general/apps_modules.html#general-install)the* Phone - Axivox* module, go to the Phone app ‣ Configuration ‣ Providers. Locate the* Axivox* provider entry, and enter the following information:

- 

OnSIP Domain: the domain that was assigned when creating an account on[ Axivox](https://manage.axivox.com/). Replace` YOURACCOUNT` with the company account name.

- 

VoIP Environment: select Production.

### Add user credentials[](#add-user-credentials)

Next, each user’s Axivox credentials must be configured in Odoo. Navigate to Settings app ‣ Users & Companies ‣ Users select the user, and click the VoIP tab.

Add the following[ Axivox credentials](#productivity-voip-view-axivox-credentials)for the user:

- 

Provider: select Axivox.

- 

Username: the Axivox SIP username.

- 

OnSip Auth Username: the Axivox SIP username.

- 

Secret: the Axivox SIP password.

Important

 Make sure to manually type the SIP password into the user’s Preferences tab. Pasting the value causes a` 401 server rejection error`.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/productivity/voip/axivox/axivox_config.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](manage_users.html)|
- [previous](../axivox.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Productivity](../../../productivity.html)»
- [Phone](../../voip.html)»
- [Axivox](../axivox.html)»
- [Odoo Phone with Axivox]()