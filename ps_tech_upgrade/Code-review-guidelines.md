## Code reviews

***

Useful links to read:

- [Odoo Guidelines](https://www.odoo.com/documentation/14.0/reference/guidelines.html#programming-in-odoo)
- [Common practices](https://github.com/odoo-ps/psbe-process/wiki/Development-common-practices)
- [OCA Guidelines](https://github.com/OCA/odoo-community.org/blob/master/website/Contribution/CONTRIBUTING.rst)

***

Things to check when you start reviewing PRs... and to pay attention to when coding!

- **Github warning**: No newline at end of file.

- Check if [Odoo Guidelines](https://www.odoo.com/documentation/14.0/reference/guidelines.html#programming-in-odoo) are followed:
    - Imports order.
    - XML IDs and naming.
    - Use of translation method '_'.
    - Variables named in English.
    - etc...

- Python files
    - For new files or ones that update imports, check if the imports are used.
    - Check file name, it should be the name of the model it contains.
    - Check for deprecated annotations like `@api.multi`.
    - Check use of `Warnings`, if can be replaced by `UserError`.
    - Check if declared variables are used.
    - Call to super can be done like `super()` instead of `super(Model, self)`.

- Model fields
    - Check for redundances in parameters, for example `store=False` in a `related` field.
    - Many2one should finish with *..._id*.
    - Many2many should finish with *..._ids*.
    - Parameters on relational fields:
        - `Many2one('comodel_name', ...)` instead of `Many2one(comodel_name='comodel_name', ...)`
        - `One2many('comodel_name', 'inverse_name', ...)` instead of `Many2one(comodel_name='comodel_name', inverse_name='inverse_name', ...)`
        - `Many2many('comodel_name', 'relation', 'column1', 'column2', ...)` instead of `Many2one(comodel_name='comodel_name', relation='relation', column1='column1', column2='column2', ...)`
    - Computed fields:
        - Check dependencies in compute method.
        - Check if computed field could be a related field instead.
        - Check if compute methods of different fields can be merged.
        - Loop inside a computed method (*for rec in self:*).
    
- Create/Write method override
    - *Create*: Check annotations (`@api.model` or `@api.model_create_multi`), use of *vals* dict and loops.
    - Check call to super and return value.

- XML files
    - Check use of *t-if="condition"* and *t-if="not condition"* is replaceable by *t-else=""*.
    - Check use of styles (could be a scss file).
    - Use of *xml_id* references instead of *id*.

- Code in general
    - Check logic, analyse if it makes sense, if it could fail on some cases, etc.
    - Sometimes logic can be improved or done in a different way, don't be afraid of leaving comments about that.
    - Check for duplicate code, you could put it into a separate function to be reused.
    - Check commented code to remove.
    - Xmlid reference from `__export__` module should be avoided. Instead, add the record to your module in a `data.xml` file. (Rename the xml_id in a migration script when necessary).
    - prefer `for sale_order in self` instead of `for rec in self`

- Tests
    - Module *\_\_init\_\_.py* file doesn't need to import test.
    - Monkey patched tests can be overriden with the same function.
        ```py
        @unittest.skip('Reason')
        def test_skipped(self):
            pass
            
        TestFile1.test = test_skipped
        TestFile2.test = test_skipped
        ```

- Migration files
    - Use of xml_id when possible.
    - Use of SQL scripts for Updates/Deletes when possible, instead of python code.

- Performance
    - Avoid calling CRUD methods in loops: for `create` collect values in vals_list and make a simple call. For `unlink`, create a recorset and make a single call, for `search`, make a general search and in the for filter by id, for `write` create a recordset when possible.

      **Instead of**
      ```py
      for element in list:
          self.env["res.partner"].create({"name": element})
      ```

      **Prefer**

      ```py
      vals_dict = []
      for element in list:
          vals_dict.append({"name": element})
      self.env["res.partner"].create(vals_dict)
      ```

      **Instead of**
      ```py
      for element in list:
          order = self.env["sale.order"].search([("name", "=", element), ("state", "=", "draft")])
      ```

      **Prefer**

      ```py
      all_orders = self.env["sale.order"].search([("state", "=", "draft")])
      for element in list:
          order = all_orders.filtered(lambda o: o.name == element)
      ```
