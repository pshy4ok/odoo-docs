> Source: https://www.odoo.com/documentation/19.0/applications/general/users/user_portals/portal_access.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/general/users/user_portals/portal_access.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/general/users/user_portals/portal_access.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/general/users/user_portals/portal_access.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/general/users/user_portals/portal_access.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/general/users/user_portals/portal_access.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/general/users/user_portals/portal_access.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/general/users/user_portals/portal_access.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/general/users/user_portals/portal_access.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/general/users/user_portals/portal_access.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/general/users/user_portals/portal_access.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/general/users/user_portals/portal_access.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/general/users/user_portals/portal_access.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/general/users/user_portals/portal_access.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/general/users/user_portals/portal_access.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/general/users/user_portals/portal_access.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/general/users/user_portals/portal_access.html)

- [Master](https://www.odoo.com/documentation/master/applications/general/users/user_portals/portal_access.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/general/users/user_portals/portal_access.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/general/users/user_portals/portal_access.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/general/users/user_portals/portal_access.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](updating_portal_info.html)|
- [previous](../user_portals.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [General settings](../../../general.html)»
- [Users](../../users.html)»
- [User portals](../user_portals.html)»
- [Granting portal access]()

# Granting portal access[](#granting-portal-access)

For the customers and vendors of a business to begin using a user portal, they must first be granted access by the business. The process to do this begins in the** Contacts** application.

## Adding portal access to a contact[](#adding-portal-access-to-a-contact)

From the main Odoo dashboard, open the Contacts application. If the contact to be granted access is not yet in the database, create an entry for them by clicking the New button and entering their details. Otherwise, choose an existing contact, then click on the**(Actions)drop-down menu and select Grant portal access.

This brings up the Portal Access Management window, which has three fields:

- 

Contact: This field is automatically populated with the name on the contact.

- 

Email: This field shows the contact’s email address used to log into the portal.

- 

Latest Authentication: The last time the user accessed the portal appears on this line. If the user has never accessed the portal, it is blank.

To grant portal access, first enter the email address the contact will use to log into the portal. This may have been automatically entered by the system if an existing contact is being granted access. Then click the Grant Access button to finish.

Note

 When portal access is granted to a Company, all contacts affiliated with that company will be granted portal access. Indiviual contacts can be removed as needed.

### Granting accesss to multiple users at once[](#granting-accesss-to-multiple-users-at-once)

To grant portal access to multiple users from a single company at once, navigate to the contact listing for that company, then click Action ‣ Grant portal access to view a list of the company’s related contacts. Click Grant Access for each contact that needs portal access. An email is sent to the specified email address, indicating that the contact is now a portal user for that Odoo database.

### Revoking portal access[](#revoking-portal-access)

Some situations may require revoking an individual’s portal access, such as when they retire or leave a company. Portal access can be revoked from a contact at any time by navigating to a contact, clicking Action ‣ Grant portal access, and then clicking Revoke Access.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/general/users/user_portals/portal_access.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](updating_portal_info.html)|
- [previous](../user_portals.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [General settings](../../../general.html)»
- [Users](../../users.html)»
- [User portals](../user_portals.html)»
- [Granting portal access]()