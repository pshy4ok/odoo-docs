> Source: https://www.odoo.com/documentation/19.0/applications/general/users/ldap.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/general/users/ldap.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/general/users/ldap.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/general/users/ldap.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/general/users/ldap.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/general/users/ldap.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/general/users/ldap.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/general/users/ldap.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/general/users/ldap.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/general/users/ldap.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/general/users/ldap.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/general/users/ldap.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/general/users/ldap.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/general/users/ldap.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/general/users/ldap.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/general/users/ldap.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/general/users/ldap.html)

- [Master](https://www.odoo.com/documentation/master/applications/general/users/ldap.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/general/users/ldap.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/general/users/ldap.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/general/users/ldap.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../companies.html)|
- [previous](azure.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [General settings](../../general.html)»
- [Users](../users.html)»
- [LDAP authentication]()

# LDAP authentication[](#ldap-authentication)

To configure LDAP authentication in Odoo:

- 

Open the Settings app, scroll down to the Integrations section, and enable LDAP Authentication.

- 

Click Save, then go back to the Integrations section and click LDAP Server.

- 

In the Set up your LDAP Server list, click New, then select the required company in the dropdown list.

- 

In the Server information section, enter the server’s IP address and port in the LDAP server address and LDAP Server port fields, respectively.

- 

Enable Use TLS to request secure TLS/SSL encryption when connecting to the LDAP server, providing the server has StartTLS enabled.

- 

In the Login information section, enter the ID and password of the account used to query the server in the LDAP binddn and LDAP password fields, respectively. If the fields are left empty, the server will perform the query anonymously.

- 

In the Process parameter section, enter:

  - 

the LDAP server’s name in the LDAP base field using LDAP format (e.g.,`dc=example,dc=com`);

  - 

`uid=%s` in the LDAP filter field.

- 

In the User information section:

  - 

Enable Create user to create a user profile in Odoo the first time someone logs in using LDAP;

  - 

Select the User template to be used to create the new user profiles. If no template is selected, the administrator’s profile is used.

Note

 When using Microsoft Active Directory (AD) for LDAP authentication, if users experience login issues despite using valid credentials, create a new system parameter to disable referral chasing in the LDAP client:

- 

[Activate the developer mode.](../developer_mode.html#developer-mode)

- 

Go to Settings ‣ Technical ‣ System Parameters and click New.

- 

Fill in the fields:

  - 

Key:`auth_ldap.disable_chase_ref`

  - 

 Value:`True`
[** Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/general/users/ldap.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../companies.html)|
- [previous](azure.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [General settings](../../general.html)»
- [Users](../users.html)»
- [LDAP authentication]()