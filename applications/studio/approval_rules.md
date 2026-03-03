> Source: https://www.odoo.com/documentation/19.0/applications/studio/approval_rules.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/studio/approval_rules.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/studio/approval_rules.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/studio/approval_rules.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/studio/approval_rules.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/studio/approval_rules.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/studio/approval_rules.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/studio/approval_rules.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/studio/approval_rules.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/studio/approval_rules.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/studio/approval_rules.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/studio/approval_rules.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/studio/approval_rules.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/studio/approval_rules.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/studio/approval_rules.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/studio/approval_rules.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/studio/approval_rules.html)

- [Master](https://www.odoo.com/documentation/master/applications/studio/approval_rules.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/studio/approval_rules.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/studio/approval_rules.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/studio/approval_rules.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](../general.html)|
- [previous](pdf_reports.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Studio](../studio.html)»
- [Approval rules]()

# Approval rules[](#approval-rules)

Approval rules are used to automate approval processes for actions. They allow you to define the criteria for when an approval is required before an action can be performed using a button.

## Configuration[](#configuration)

To add approval rules with Studio, proceed as follows:

- 

[Open Studio](../studio.html#studio-access)and switch to the required[ view](views.html).

- 

Select the button to which the rule should be applied.

- 

Click** Add an approval step in the** Properties tab.

- 

Specify which users are responsible for approving the action by using one of the following fields or both:

  - 

Approvers to specify one or several users;

  - 

Approver Group to specify one user group.

Note

 An activity is created for all users set as Approvers when their approval is requested.

- 

(*optional*) Select the Users to Notify via an internal note when the action is approved or rejected.

- 

(*optional*) Add a Description to be displayed on the button.

Tip

 You can specify under which condition(s) an approval step should be applied by clicking the**(filter) icon next to the Approvers field.

To add another approval step, click** Add an approval step. When there are multiple steps, you can:

- 

Enable Exclusive Approval on any step so that a user who approves a step cannot approve another step for the same record.

- 

Change the Approval Order of the steps by selecting a number,`1` being the first step,`2` the second step, and so on. A user responsible for a higher step can approve/reject previous step(s) unless Exclusive Approval is selected.

Click the**(trash) icon next to the Approvers field to remove an approval step.

Tip

 You can create[ user groups](../general/users/access_rights.html#access-rights-groups)specifically for approvals.

## Use[](#use)

Once an approval rule has been defined for a button, a** user avatar** icon is displayed next to the button’s label for each approval step. Clicking an icon reveals the step(s).

Note

 If an unauthorized user clicks the button, an error message is displayed and an activity is created for the users specified in the Approvers field, if any.

Authorized users can:

- 

Perform the action directly by clicking the button if it is the last/only approval step.

- 

Approve the action and let another user perform it - or move it to the next approval step - by clicking the** user avatar** icon next to the button’s label, then clicking the**(approve).

- 

Reject the action by clicking the** user avatar** icon next to the button’s label and then the**(reject) button.

- 

(only for users selected under the Approvers field) Delegate their approval rights to one or several users for** all records** by:

  - 

Clicking the**(kanban view) icon and then Delegate.

  - 

Selecting one or several Approvers,Until when they will have approval rights (forever if left empty), and, optionally, the user(s) who should be notified via an internal note using the Notify to field.

Tip

- 

 A user who approves/rejects an action can revoke their decision by clicking the** user avatar** icon next to the button’s label and then the**(revoke) button. They can also revoke the decision of other users for steps with a lower Approval Order unless Exclusive Approval is enabled.

- 

Approvals are tracked in the record’s chatter. An approval entry is also created every time a Studio approval-related action is performed. To access approval entries,[activate the developer mode](../general/developer_mode.html)and go to Settings ‣ Technical ‣ Studio Approval Entries.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/studio/approval_rules.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](../general.html)|
- [previous](pdf_reports.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Studio](../studio.html)»
- [Approval rules]()