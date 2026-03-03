> Source: https://www.odoo.com/documentation/19.0/applications/general/users/facebook.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/general/users/facebook.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/general/users/facebook.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/general/users/facebook.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/general/users/facebook.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/general/users/facebook.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/general/users/facebook.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/general/users/facebook.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/general/users/facebook.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/general/users/facebook.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/general/users/facebook.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/general/users/facebook.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/general/users/facebook.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/general/users/facebook.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/general/users/facebook.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/general/users/facebook.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/general/users/facebook.html)

- [Master](https://www.odoo.com/documentation/master/applications/general/users/facebook.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/general/users/facebook.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/general/users/facebook.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/general/users/facebook.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](google.html)|
- [previous](user_portals/updating_portal_info.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [General settings](../../general.html)»
- [Users](../users.html)»
- [Facebook sign-in authentication]()

# Facebook sign-in authentication[](#facebook-sign-in-authentication)

The* Facebook* OAuth sign-in function allows Odoo users to sign in to their database with their Facebook account.

Danger

 Databases housed on Odoo.com should** not** use OAuth login for the owner or administrator of the database, as it would unlink the database from their Odoo.com account. If OAuth is setup for that user, the database can no longer be duplicated, renamed, or otherwise managed from the Odoo.com portal.

## Meta for Developers setup[](#meta-for-developers-setup)

Go to[ Meta for Developers](https://developers.facebook.com/)and log in. Click My Apps. On the Apps page, click Create App.

On the Use cases page, select Authenticate and request data from users with Facebook Login, then click Next.

In the Add an app name field, enter` Odoo Login OAuth`, or a similar title.

Note

 The App contact email automatically defaults to the email address associated with the Meta account. If this email address is not regularly monitored, it may be wise to use another email address.

Click Next. Review the Publishing requirements, the Meta Platform Terms, and Developer Policies. Then, click Create app.

Important

 Clicking Create app may require password re-entry.

### Customize app[](#customize-app)

After the new app is created, the Dashboard page appears, with a list of steps to be completed before the app can be published. From here, click Customize adding a Facebook Login button.

On the Customize page, click Settings.

In the Valid OAuth Redirect URIs field, enter` https://<odoo base url>/auth_oauth/signin`, replacing`<odoo base url>`with the URL of the applicable database.

Example

 If a database has the URL` https://example.odoo.com`, the URL` https://example.odoo.com/auth_oauth/signin` would be entered in the Valid OAuth Redirect URIs field.

Click Save changes when finished.

### Configure settings[](#configure-settings)

At the far left of the page, click App settings ‣ Basic. This page contains additional settings that are required before the app can be submitted for approval.

In the Privacy Policy URL field, enter` https://www.odoo.com/privacy`.

Note

[ https://www.odoo.com/privacy](https://www.odoo.com/privacy)is the default privacy policy for databases hosted on Odoo.com.

Click the App Icon field to open a file upload window. From here, select and upload an app icon.

In the User data deletion field, enter` https://www.odoo.com/documentation/17.0/administration/odoo_accounts.html`.

Note

 This document provides instructions on how a user can delete their Odoo account.

Lastly, click the Category field, and select Business and pages from the drop-down menu.

Click Save changes.

### Capture app ID[](#capture-app-id)

After the app is created, and approved, select and copy the App ID. Paste this information on a clipboard or notepad file, as it is needed in a later step to complete the setup.

### Publish[](#publish)

On the left side of the page, click Publish. Depending on the status of the connected Facebook account, additional verification and testing steps may be required, and are listed on this page.

After reviewing the information, click Publish.

See also

 Additional information regarding Meta App Development, including further details on building, testing, and use cases, can be found in the[ Meta for developers documentation](https://developers.facebook.com/docs/development).

## Odoo setup[](#odoo-setup)

First, activate[ Developer mode](../developer_mode.html#developer-mode-activation).

Navigate to the Settings app, and scroll down to the Integrations section. There, tick the checkbox labeled,OAuth Authentication. Click Save.

Then, sign in to the database once the login screen loads.

After successfully logging in, navigate to Settings app ‣ Users & Companies ‣ OAuth Providers. Click Facebook Graph.

In the Client ID field, enter the[ App ID](#users-app-id)from the previous section, then tick the Allowed checkbox.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/general/users/facebook.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](google.html)|
- [previous](user_portals/updating_portal_info.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [General settings](../../general.html)»
- [Users](../users.html)»
- [Facebook sign-in authentication]()