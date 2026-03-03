> Source: https://www.odoo.com/documentation/19.0/applications/websites/website/configuration/spam_protection.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/websites/website/configuration/spam_protection.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/websites/website/configuration/spam_protection.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/websites/website/configuration/spam_protection.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/websites/website/configuration/spam_protection.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/websites/website/configuration/spam_protection.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/websites/website/configuration/spam_protection.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/websites/website/configuration/spam_protection.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/websites/website/configuration/spam_protection.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/websites/website/configuration/spam_protection.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/websites/website/configuration/spam_protection.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/websites/website/configuration/spam_protection.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/websites/website/configuration/spam_protection.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/websites/website/configuration/spam_protection.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/websites/website/configuration/spam_protection.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/websites/website/configuration/spam_protection.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/websites/website/configuration/spam_protection.html)

- [Master](https://www.odoo.com/documentation/master/applications/websites/website/configuration/spam_protection.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/websites/website/configuration/spam_protection.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/websites/website/configuration/spam_protection.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/websites/website/configuration/spam_protection.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](cdn.html)|
- [previous](multi_website.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [Website](../../website.html)»
- [Configuration](../configuration.html)»
- [Forms spam protection]()

# Forms spam protection[](#forms-spam-protection)

[Cloudflare Turnstile](#cloudflare-turnstile)and[ Google reCAPTCHA v3](#google-recaptcha)protect website forms, web sign-up pages, and password reset pages against spam and abuse. They attempt to distinguish between human and bot submissions using non-interactive challenges based on telemetry and visitor behavior.

Important

 We recommend using** Cloudflare Turnstile** as reCAPTCHA v3 may not be compliant with local data protection regulations.

Note

 All pages using the Form,Newsletter Block,Newsletter Popup snippets, and the eCommerce Extra Step During Checkout form are protected by both tools.**Web sign-up pages** and** password reset pages** are also protected.

See also

- 

[ Cloudflare Turnstile’s documentation](https://developers.cloudflare.com/turnstile/)

- 

[Google’s reCAPTCHA v3 guide](https://developers.google.com/recaptcha/docs/v3)

## Cloudflare Turnstile configuration[](#cloudflare-turnstile-configuration)

### On Cloudflare[](#on-cloudflare)

- 

[Create](https://dash.cloudflare.com/sign-up)a Cloudflare account or use an existing one and[ log in](https://dash.cloudflare.com/login).

- 

On the dashboard navigation sidebar, click Turnstile.

- 

On the Turnstile Sites page, click Add Site.

- 

Add a Site name to identify it easily.

- 

Enter or select the website’s Domain(e.g.,*example.com* or* subdomain.example.com*).

- 

Select a Widget Mode:

  - 

The Managed mode is** recommended**, as visitors can be prompted to check a box confirming they are human if deemed necessary by Turnstile.

  - 

For the Non-interactive and Invisible modes, visitors are never prompted to interact. In Non-interactive mode, a loading widget can be displayed to warn visitors that Turnstile protects the form; however, the widget is not supported by Odoo.

Note

 If the Turnstile check fails, visitors are not able to submit the form, and the following error message is displayed:

- 

Click Create.

The generated keys are then displayed. Leave the page open for convenience, as copying the keys in Odoo is required next.

### On Odoo[](#on-odoo)

- 

From the database dashboard, click Settings. Under Integrations, enable Cloudflare Turnstile and click Save.

- 

Open the Cloudflare Turnstile page, copy the Site Key, and paste it into the CF Site Key field in Odoo.

- 

Open the Cloudflare Turnstile page, copy the Secret Key, and paste it into the CF Secret Key field in Odoo.

- 

Click Save.

Tip

 Navigate to Turnstile on your Cloudflare account to view the solve rates and access more settings.

## reCAPTCHA v3 configuration[](#recaptcha-v3-configuration)

Warning

 reCAPTCHA v3 may not be compliant with local data protection regulations.

### On Google[](#on-google)

Open[ the reCAPTCHA website registration page](https://www.google.com/recaptcha/admin/create). Log in or create a Google account if necessary.

On the website registration page:

- 

Give the website a Label.

- 

Leave the reCAPTCHA type on Score based (v3).

- 

Enter one or more Domains(e.g.,*example.com* or* subdomain.example.com*).

- 

Under Google Cloud Platform, a project is automatically selected if one was already created with the logged-in Google account. If not, one is automatically created. Click Google Cloud Platform to select a project yourself or rename the automatically created project.

- 

Agree to the terms of service.

- 

Click Submit.

A new page with the generated keys is then displayed. Leave it open for convenience, as copying the keys to Odoo is required next.

### On Odoo[](#id1)

- 

From the database dashboard, click Settings. Under Integrations, enable reCAPTCHA if needed.

Warning

 Do not disable the reCAPTCHA feature or uninstall the Google reCAPTCHA integration module, as many other modules would also be removed.

- 

Open the Google reCAPTCHA page, copy the Site key, and paste it into the Site Key field in Odoo.

- 

Open the Google reCAPTCHA page, copy the Secret key, and paste it into the Secret Key field in Odoo.

- 

Change the default Minimum score(`0.70`) if necessary, using a value between` 1.00` and` 0.00`. The higher the threshold is, the more difficult it is to pass the reCAPTCHA, and vice versa. Out of the 11 levels, only the following four score levels are available by default:`0.1`,`0.3`,`0.7` and` 0.9`.

- 

Click Save.

See also

[ Interpret reCAPTCHA scores - Google documentation](https://cloud.google.com/recaptcha/docs/interpret-assessment-website#interpret_scores)

You can notify visitors that reCAPTCHA protects a form. To do so, open the website editor and navigate to the form. Then, click somewhere on the form, and on the right sidebar’s Customize tab, toggle Show reCAPTCHA Policy found under the Form section.

Note

 If the reCAPTCHA check fails, the following error message is displayed:

Tip

 Analytics and additional settings are available on[ Google’s reCAPTCHA administration page](https://www.google.com/recaptcha/admin/). For example, you can receive email alerts if Google detects suspicious traffic on your website or view the percentage of suspicious requests, which could help you determine the right minimum score.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/websites/website/configuration/spam_protection.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](cdn.html)|
- [previous](multi_website.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [Website](../../website.html)»
- [Configuration](../configuration.html)»
- [Forms spam protection]()