> Source: https://www.odoo.com/documentation/19.0/administration/odoo_sh/advanced/frequent_technical_questions.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/administration/odoo_sh/advanced/frequent_technical_questions.html)
- [ES](https://www.odoo.com/documentation/19.0/es/administration/odoo_sh/advanced/frequent_technical_questions.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/administration/odoo_sh/advanced/frequent_technical_questions.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/administration/odoo_sh/advanced/frequent_technical_questions.html)
- [ID](https://www.odoo.com/documentation/19.0/id/administration/odoo_sh/advanced/frequent_technical_questions.html)
- [IT](https://www.odoo.com/documentation/19.0/it/administration/odoo_sh/advanced/frequent_technical_questions.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/administration/odoo_sh/advanced/frequent_technical_questions.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/administration/odoo_sh/advanced/frequent_technical_questions.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/administration/odoo_sh/advanced/frequent_technical_questions.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/administration/odoo_sh/advanced/frequent_technical_questions.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/administration/odoo_sh/advanced/frequent_technical_questions.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/administration/odoo_sh/advanced/frequent_technical_questions.html)
- [TH](https://www.odoo.com/documentation/19.0/th/administration/odoo_sh/advanced/frequent_technical_questions.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/administration/odoo_sh/advanced/frequent_technical_questions.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/administration/odoo_sh/advanced/frequent_technical_questions.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/administration/odoo_sh/advanced/frequent_technical_questions.html)

- [Master](https://www.odoo.com/documentation/master/administration/odoo_sh/advanced/frequent_technical_questions.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/administration/odoo_sh/advanced/frequent_technical_questions.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/administration/odoo_sh/advanced/frequent_technical_questions.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/administration/odoo_sh/advanced/frequent_technical_questions.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../../on_premise.html)|
- [previous](submodules.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Database management](../../../administration.html)»
- [Odoo.sh](../../odoo_sh.html)»
- [Advanced](../advanced.html)»
- [Frequent Technical Questions]()

# Frequent Technical Questions[](#frequent-technical-questions)

## “Scheduled actions do not run at the exact time they were expected”[](#scheduled-actions-do-not-run-at-the-exact-time-they-were-expected)

On the Odoo.sh platform, we cannot guarantee an exact running time for scheduled actions.

This is due to the fact that there might be multiple customers on the same server, and we must guarantee a fair share of the server for every customer. Scheduled actions are therefore implemented slightly differently than on a regular Odoo server, and are run on a* best effort* policy.

Warning

 Do not expect any scheduled action to be run more often than every 5 min.

## Are there “best practices” regarding scheduled actions?[](#are-there-best-practices-regarding-scheduled-actions)

**Odoo.sh always limits the execution time of scheduled actions (*aka* crons).**Therefore, you must keep this fact in mind when developing your own crons.

We advise that:

- 

Your scheduled actions should work on small batches of records.

- 

Your scheduled actions should commit their work after processing each batch; this way, if they get interrupted by the time-limit, there is no need to start over.

- 

Your scheduled actions should be[ idempotent](https://stackoverflow.com/a/1077421/3332416): they must not cause side-effects if they are started more often than expected.

## How can I automate tasks when an IP address change occurs?[](#how-can-i-automate-tasks-when-an-ip-address-change-occurs)

**Odoo.sh notifies project administrators of IP address changes.**Additionally, when the IP address of a production instance changes, an HTTP` GET` request is made to the path`/_odoo.sh/ip-change` with the new IP address included as a query string parameter (`new`), along with the previous IP address as an additional parameter (`old`).

This mechanism allows custom actions to be applied in response to the IP address change (e.g., sending an email, contacting a firewall API, configuring database objects, etc.)

For security reasons, the`/_odoo.sh/ip-change` route is accessible only internally by the platform itself and returns a` 403` response if accessed through any other means.

Here is a pseudo-implementation example:

```
class IPChangeController(http.Controller):

    @http.route('/_odoo.sh/ip-change', auth='public')
    def ip_change(self, old=None, new=None):
        _logger.info("IP address changed from %s to %s", old, new)
        # Then perform whatever action required for your use case, e.g., update an
        # ir.config_parameter, send an email, contact an external firewall service's API, ...
        return 'ok'

```

[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/administration/odoo_sh/advanced/frequent_technical_questions.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../../on_premise.html)|
- [previous](submodules.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Database management](../../../administration.html)»
- [Odoo.sh](../../odoo_sh.html)»
- [Advanced](../advanced.html)»
- [Frequent Technical Questions]()