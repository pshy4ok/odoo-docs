> Source: https://www.odoo.com/documentation/19.0/applications/essentials/contacts/merge.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/essentials/contacts/merge.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/essentials/contacts/merge.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/essentials/contacts/merge.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/essentials/contacts/merge.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/essentials/contacts/merge.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/essentials/contacts/merge.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/essentials/contacts/merge.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/essentials/contacts/merge.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/essentials/contacts/merge.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/essentials/contacts/merge.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/essentials/contacts/merge.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/essentials/contacts/merge.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/essentials/contacts/merge.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/essentials/contacts/merge.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/essentials/contacts/merge.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/essentials/contacts/merge.html)

- [Master](https://www.odoo.com/documentation/master/applications/essentials/contacts/merge.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/essentials/contacts/merge.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/essentials/contacts/merge.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/essentials/contacts/merge.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../export_import_data.html)|
- [previous](../contacts.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Odoo essentials](../../essentials.html)»
- [Contacts](../contacts.html)»
- [Merge contacts]()

# Merge contacts[](#merge-contacts)

Odoo’s* Contacts* application allows user’s to merge duplicate contacts, without losing any information in the process. This keeps the database organized, and prevents contacts from being contacted by more than one salesperson.

## Merge duplicate contacts[](#merge-duplicate-contacts)

Danger

 Merging is an irreversible action. Do** not** merge contacts unless absolutely certain they should be combined.

Navigate to the Contacts app, and select the**(list)icon. Select two or more duplicate contacts from the list, and tick the checkbox (on the far-left) for the contacts that should be merged. Then, click the** Actions icon, and select Merge from the resulting drop-down menu.

This opens the Merge pop-up window. From here, review the details of the contacts before confirming they should be merged. If any contacts in the list should** not** be merged, click the**(delete)icon at the far right of the contact.

Tip

 Click the individual contact to open the record for that contact, and view additional information.

Click the Destination Contact field, and select an option from the drop-down list. This field defaults to the contact record that was created first in the system.

After confirming the information on the pop-up window, click Merge Contacts.

## Deduplicate contacts[](#deduplicate-contacts)

After the merge is finished, a pop-up window appears confirming it is complete. This pop-up window also contains a Deduplicate the other Contacts button. This feature searches for duplicated records, based on selected criteria, and merges them automatically, or after manual approval.

Click the Deduplicate the other Contacts button to open the Deduplicate Contacts pop-up window.

Select one or more fields to be used in the search for duplicated records. Duplicated contacts can be searched, based on the following criteria:

- 

Email

- 

 Name

- 

 Is Company

- 

 VAT

- 

 Parent Company

 Note

 If more than one field is selected, only records that have** all** fields in common are suggested as duplicates.

If necessary, select criteria to be used to exclude potential duplicates from the search. Potential duplicates can be excluded from the search, based on the following criteria:

- 

A user associated to the contact

- 

 Journal Items associated to the contact

 After confirming the search criteria, click either Merge with Manual Check,Merge Automatically, or Merge Automatically all process.

If Merge with Manual Check is selected, complete the merge by following the[ steps above](#contacts-merge-duplicate).
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/essentials/contacts/merge.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../export_import_data.html)|
- [previous](../contacts.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Odoo essentials](../../essentials.html)»
- [Contacts](../contacts.html)»
- [Merge contacts]()