> Source: https://www.odoo.com/documentation/19.0/developer/tutorials/server_framework_101/10_constraints.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/tutorials/server_framework_101/10_constraints.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/tutorials/server_framework_101/10_constraints.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/tutorials/server_framework_101/10_constraints.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/tutorials/server_framework_101/10_constraints.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/tutorials/server_framework_101/10_constraints.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/tutorials/server_framework_101/10_constraints.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/tutorials/server_framework_101/10_constraints.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/tutorials/server_framework_101/10_constraints.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/tutorials/server_framework_101/10_constraints.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/tutorials/server_framework_101/10_constraints.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/tutorials/server_framework_101/10_constraints.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/tutorials/server_framework_101/10_constraints.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/tutorials/server_framework_101/10_constraints.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/tutorials/server_framework_101/10_constraints.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/tutorials/server_framework_101/10_constraints.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/tutorials/server_framework_101/10_constraints.html)

- [Master](https://www.odoo.com/documentation/master/developer/tutorials/server_framework_101/10_constraints.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/tutorials/server_framework_101/10_constraints.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/tutorials/server_framework_101/10_constraints.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/tutorials/server_framework_101/10_constraints.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](11_sprinkles.html)|
- [previous](09_actions.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [Tutorials](../../tutorials.html)»
- [Server framework 101](../server_framework_101.html)»
- [Chapter 10: Constraints]()

# Chapter 10: Constraints[](#chapter-10-constraints)

The[ previous chapter](09_actions.html)introduced the ability to add some business logic to our model. We can now link buttons to business code, but how can we prevent users from entering incorrect data? For example, in our real estate module nothing prevents users from setting a negative expected price.

Odoo provides two ways to set up automatically verified invariants:[`Python constraints`](../../reference/backend/orm.html#odoo.api.constrains)and` SQL constraints`.

## SQL[](#sql)

**Reference**: the documentation related to this topic can be found in[ Models](../../reference/backend/orm.html#reference-orm-models)and in the[ PostgreSQL’s documentation](https://www.postgresql.org/docs/12/ddl-constraints.html).

Note

** Goal**: at the end of this section:

- 

Amounts should be (strictly) positive

- 

 Property types and tags should have a unique name

 SQL objects are defined through` Constraint` attributes.

Simple example:

```
_check_percentage = models.Constraint(
    'CHECK(percentage >= 0 AND percentage <= 100)',
    'The percentage of an analytic distribution should be between 0 and 100.',
)

```

Exercise

 Add SQL constraints.

Add the following constraints to their corresponding models:

- 

A property expected price must be strictly positive

- 

 A property selling price must be positive

- 

 An offer price must be strictly positive

- 

 A property tag name and property type name must be unique

 Tip: search for the` unique` keyword in the Odoo codebase for examples of unique names.

Restart the server with the`-u estate` option to see the result. Note that you might have data that prevents a SQL constraint from being set. An error message similar to the following might pop up:

```
ERROR rd-demo odoo.schema: Table 'estate_property_offer': unable to add constraint 'estate_property_offer_check_price' as CHECK(price > 0)

```

For example, if some offers have a price of zero, then the constraint can’t be applied. You can delete the problematic data in order to apply the new constraints.

## Python[](#python)

**Reference**: the documentation related to this topic can be found in[` constrains()`](../../reference/backend/orm.html#odoo.api.constrains).

Note

** Goal**: at the end of this section, it will not be possible to accept an offer lower than 90% of the expected price.

SQL constraints are an efficient way of ensuring data consistency. However it may be necessary to make more complex checks which require Python code. In this case we need a Python constraint.

A Python constraint is defined as a method decorated with[` constrains()`](../../reference/backend/orm.html#odoo.api.constrains)and is invoked on a recordset. The decorator specifies which fields are involved in the constraint. The constraint is automatically evaluated when any of these fields are modified . The method is expected to raise an exception if its invariant is not satisfied:

```
from odoo.exceptions import ValidationError

...

@api.constrains('date_end')
def _check_date_end(self):
    for record in self:
        if record.date_end < fields.Date.today():
            raise ValidationError("The end date cannot be set in the past")
    # all records passed the test, don't return anything

```

A simple example can be found[ here](https://github.com/odoo/odoo/blob/274dd3bf503e1b612179db92e410b336bfaecfb4/addons/stock/models/stock_quant.py#L239-L244).

Exercise

 Add Python constraints.

Add a constraint so that the selling price cannot be lower than 90% of the expected price.

Tip: the selling price is zero until an offer is validated. You will need to fine tune your check to take this into account.

Warning

 Always use the` float_compare()`and` float_is_zero()`methods from` odoo.tools.float_utils` when working with floats!

Ensure the constraint is triggered every time the selling price or the expected price is changed!

SQL constraints are usually more efficient than Python constraints. When performance matters, always prefer SQL over Python constraints.

Our real estate module is starting to look good. We added some business logic, and now we make sure the data is consistent. However, the user interface is still a bit rough. Let’s see how we can improve it in the[ next chapter](11_sprinkles.html).
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/tutorials/server_framework_101/10_constraints.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](11_sprinkles.html)|
- [previous](09_actions.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [Tutorials](../../tutorials.html)»
- [Server framework 101](../server_framework_101.html)»
- [Chapter 10: Constraints]()