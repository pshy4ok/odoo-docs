> Source: https://www.odoo.com/documentation/19.0/applications/general/integrations/google_translate.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/general/integrations/google_translate.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/general/integrations/google_translate.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/general/integrations/google_translate.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/general/integrations/google_translate.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/general/integrations/google_translate.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/general/integrations/google_translate.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/general/integrations/google_translate.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/general/integrations/google_translate.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/general/integrations/google_translate.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/general/integrations/google_translate.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/general/integrations/google_translate.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/general/integrations/google_translate.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/general/integrations/google_translate.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/general/integrations/google_translate.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/general/integrations/google_translate.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/general/integrations/google_translate.html)

- [Master](https://www.odoo.com/documentation/master/applications/general/integrations/google_translate.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/general/integrations/google_translate.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/general/integrations/google_translate.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/general/integrations/google_translate.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](cloud_storage.html)|
- [previous](geolocation.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [General settings](../../general.html)»
- [Integrations](../integrations.html)»
- [Google Translate]()

# Google Translate[](#google-translate)

*Google Translate* can be used to translate user generated text in the Odoo chatter.

## Google API console[](#google-api-console)

A majority of the setup for integrating* Google Translate* into Odoo is done with the* Google API console*. Once the following processes are complete, an* API key* is created to input in Odoo.

See also

[ Google Translate setup on Google](https://cloud.google.com/translate/docs/setup)

### Create a new project[](#create-a-new-project)

To get started, go to the[ Google API Console](https://console.developers.google.com). Then, log in with a* Google Workspace* account, if there is one. If not, log in with a personal Gmail account (this should match the email address that has billing attached to it).

Next, click Create Project on the far-right of the OAuth consent screen.

Tip

 If the* Google API Console* has existing projects, click the drop-down menu next to the Google Cloud icon, and a pop-over window appears. Next, click New Project top-right of the pop-over window.

On the New Project screen, rename the Project name to` Odoo Translate`, and browse for the Location. Set the Location as the* Google Workspace organization*. If a personal Gmail account is being used, leave the Location as No Organization.

Click on Create to finish this step.

### API library[](#api-library)

Next, the* Cloud Translation API* needs to be installed on this newly-created project. To do that, click Library in the left menu. Then, search the term` Cloud Translation API`, and click into the result. This should be a* Google Enterprise API* labeled Cloud Translation API.

Click Enable to install the library on this project.

Important

 Using the* Google Translate* API** requires** a current billing account with[ Google](https://myaccount.google.com/).

Once a billing account is setup with* Google* and the library is enabled, click Manage to finish configuration on the API.

### Create credentials[](#create-credentials)

Now that the project is set up, and the* Cloud Translation API* is enabled, credentials** must** be created. This includes the* API key*.

To begin this process, click Credentials in the left sidebar menu.

Then, click Create Credentials in the top menu, and select API key from the drop-down menu.

Copy the API key for use in the next section.

Important

 For security purposes, the usage of the* API key* can be restricted.

To do that, go to the* API restrictions* by clicking on Edit API key in the pop-over window, or by clicking on the listed API key on the Credentials page. From here, key restrictions can be set. This includes setting an application to restrict the use of the API key, and whether this API key can call any API.

It is recommended that the Odoo* Translate API* be restricted to** only** allow requests from the configured Odoo database and to the* Cloud Translation API*.

To add the website restriction, click Websites, under the Set an application restriction. Then, enter the address of the database* Google Translate* is being used in, by clicking on Add. Lastly, add the URL, and click Done.

To restrict use of the key to a selected API, first, select Restrict key, under the API restrictions section. Then use the drop-down menu to choose the API being configured (*Cloud Translation API*).

Tip

- 

 Save the API key: copy the API key and store it somewhere secure.

- 

Do** not** share the API key publicly or expose it in client-side code.

## Odoo configuration[](#odoo-configuration)

To access the integration in Odoo, navigate to the Settings app ‣ Discuss section. Enter the API key into the field labeled Message Translation. Then,Save the settings, and* Google Translate* can be used in any chatter throughout the database.

## Translate chatter[](#translate-chatter)

To translate a user’s text from another language, click the… (three dot)icon menu to the right of the chatter. Then, select Translate. The content translates to the* language* set on the user’s preferences.

See also

[ Change languages](../users/language.html#language-install)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/general/integrations/google_translate.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](cloud_storage.html)|
- [previous](geolocation.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [General settings](../../general.html)»
- [Integrations](../integrations.html)»
- [Google Translate]()