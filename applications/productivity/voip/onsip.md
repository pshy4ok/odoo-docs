> Source: https://www.odoo.com/documentation/19.0/applications/productivity/voip/onsip.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/productivity/voip/onsip.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/productivity/voip/onsip.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/productivity/voip/onsip.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/productivity/voip/onsip.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/productivity/voip/onsip.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/productivity/voip/onsip.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/productivity/voip/onsip.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/productivity/voip/onsip.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/productivity/voip/onsip.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/productivity/voip/onsip.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/productivity/voip/onsip.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/productivity/voip/onsip.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/productivity/voip/onsip.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/productivity/voip/onsip.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/productivity/voip/onsip.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/productivity/voip/onsip.html)

- [Master](https://www.odoo.com/documentation/master/applications/productivity/voip/onsip.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/productivity/voip/onsip.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/productivity/voip/onsip.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/productivity/voip/onsip.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](axivox.html)|
- [previous](../voip.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [Phone](../voip.html)»
- [Odoo Phone with OnSIP]()

# Odoo Phone with OnSIP[](#odoo-phone-with-onsip)

[OnSIP](https://info.onsip.com/odoo/)is a VoIP provider that can be set up to work with* Odoo Phone*. An OnSIP account is required to use this service.

Important

 Before setting up an account with OnSIP, verify the following requirements:

- 

The business phone numbers are portable to OnSIP. Some providers may be unable to release the phone number due to local or regional guidelines.

- 

The locations of the company and its call recipients are covered by OnSIP services.

OnSIP VoIP services are available in the United States (US) only. A US billing address and US credit card are required to use the service. Pricing may vary in Alaska or Hawaii.

## Configure OnSIP in Odoo[](#configure-onsip-in-odoo)

To configure OnSIP services in the Odoo database, first[ install](../../general/apps_modules.html#general-install)the* Phone* app.

### View credentials in OnSIP[](#view-credentials-in-onsip)

To view the necessary OnSIP credentials, navigate to[ OnSIP](https://www.onsip.com/)and log in, then click the Administrators link in the top-right corner of the page.

Next, in the menu on the left-hand side, click Users and select the user to be configured. The USER INFO tab opens to the right.

Click on the Phone Settings tab to view OnSIP configuration credentials.

### Add OnSIP credentials[](#add-onsip-credentials)

After[ installing](../../general/apps_modules.html#general-install)the* Phone - OnSIP* module, go to the Phone app ‣ Configuration ‣ Providers. Locate the* OnSIP* provider entry, and enter the following information:

- 

OnSIP Domain: the domain that was assigned when creating an account on[ OnSIP](https://www.onsip.com/). Replace` YOURACCOUNT` with the company account name.

- 

VoIP Environment: select Production.

### Configure user settings[](#configure-user-settings)

Next, each user’s OnSIP credentials must be configured in Odoo. Navigate to Settings app ‣ Users & Companies ‣ Users select the user, and click the* VoIP* tab.

Add the following[ OnSIP credentials](#productivity-voip-view-onsip-credentials)for the user:

- 

Provider: select OnSIP.

- 

Username: the user’s OnSIP username.

- 

OnSIP Auth Username: the user’s Auth Username.

- 

Secret: the user’s SIP Password.

Once the OnSIP credentials have been saved, the user can make calls with Odoo** Phone** by clicking the**(Phone)icon in the top-right corner of Odoo.

See also

 For additional setup and troubleshooting steps, see[ OnSIP’s knowledge base](https://support.onsip.com/hc/en-us).

## Handle incoming calls[](#handle-incoming-calls)

Incoming calls appear in the[*Phone* widget](voip_widget.html). Click the green📞 (phone)icon to answer the call, or click the red📞 (phone)icon to ignore the call.

## Troubleshooting[](#troubleshooting)

### Missing parameters[](#missing-parameters)

If a* Missing Parameters* message appears in the Odoo** Phone** widget, refresh the browser and try again.

### Incorrect number[](#incorrect-number)

If an* Incorrect Number* message appears in the Odoo** Phone** widget, make sure to include the phone number’s international country code. For example: in the phone number` 16505555555`,`1` is the international country code for the United States.

See also

 For a list of comprehensive country codes, visit:[https://countrycode.org](https://countrycode.org).

## OnSIP smartphone app[](#onsip-smartphone-app)

To make and receive phone calls outside of Odoo, users can use any SIP softphone app in parallel with Odoo** Phone**. The OnSIP softphone app is available on Windows, macOS, Linux, iOS, and Android.

See also

- 

[ Devices and integrations](devices_integrations.html)

- 

[OnSIP app download](https://www.onsip.com/app/download)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/productivity/voip/onsip.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](axivox.html)|
- [previous](../voip.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [Phone](../voip.html)»
- [Odoo Phone with OnSIP]()