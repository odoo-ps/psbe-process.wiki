```python
from odoo.upgrade import util #A tester, sinon ajouter util dans le dossier migration
from odoo import api, SUPERUSER_ID

import logging
_logger = logging.getLogger(__name__)

def migrate(cr, version):
    env = api.Environment(cr, SUPERUSER_ID, {})

    cr.execute("SELECT count(*) as total FROM ir_module_module WHERE demo='True'")
    if str(cr.fetchone()[0]) != '0':
        _logger.info('En dev ! Exit migration ')
        return ""

    _logger.info('###################################################################################')
    _logger.info('Begin migration')

    # utils.remove_field(cr, 'account.invoice', 'margin')
    # utils.remove_field(cr, 'account.invoice.line', 'sub_margin')
    # utils.remove_field(cr, 'account.invoice.line', 'cost')
    # utils.remove_field(cr, 'account.invoice.line', 'total_cost')
   
    _logger.info('End migration')
    _logger.info('###################################################################################')
```
