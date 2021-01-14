# Tips and tricks

In order to develop more efficiently and not waste time, here are a few tips and tricks on how to find information, debug, etc...

## Find information

##### Find XML-ids

The fastest and easiest way to find a view's xml id is to navigate to it and access the little bug on the top right.

![bug logo](../imgs/bug.png)

If it is a view, find the <em>Edit view</em> button. It is in French here, but you get the idea.

![edit view button](../imgs/edit_view.png)

and then you will find the external xml id in the wizard that pops up

![xml id](../imgs/external_id.png)

If it is **not a view**, you can access the XML-id by looking inside the <em>Metadata</em> section instead of the <em>Edit view</em> section. This should be located above the <em>Edit view</em> section.

##### Find a model

The easiest way to find the model of a record is to look in the url when you are on a view linked to the model you are looking for.

![model](../imgs/model.png)

##### Find fields in a model

There are two ways to find the fields of a model. The first one is to look directly inside the model .py file by searching through the odoo code. Usually you can find it with <em>CTRL + SHIFT + F</em> with the search term <em>_name = 'modelname'</em>

The second way is to search through the Odoo interface by typing <em>Models</em> on the main menu and accessing the <em>Models</em> section inside the <em>Database Structure</em> section

## Debug

##### Python

Adding <code>import ipdb; ipdb.set_trace()</code> at the line where you want the debugging to start will launch the debugger in the terminal when the system reaches this line. If you installed the Python addon suggested [here](../ps_tech/PS-Tech-Presentation.md), you should be able to just type <code>ipdb</code> and a code snippet should be shown, just press enter and the whole line will be automatically added.

When running the <code>ipdb</code>, make sure to add <code>--limit-time-cpu 999999999 --limit-time-real 999999999</code> if you will spend some time inside the <code>ipdb</code>. Otherwise, the terminal will break and you will have to kill it.

For more information on how to use the <code>ipdb</code>, you can visit this [link](https://xxx-cook-book.gitbooks.io/python-cook-book/content/Debug/ipdb.html)

##### XML

Use <code>raise Warning()</code> in order to display information on your screen, a bit like a <code>print</code> in Python or <code>console.log</code> in Javascript but in a Warning popup. You don't need to import anything. Note that this is only useful for crons (i.e. ir.cron), server actions (i.e. ir.actions.server) and base automation (i.e. base.automation)

You could also edit the <code>def safe_eval</code> method by adding an <code>ipdb</code> in order to debug locally. Or you could use <code>log(message, level='info')</code> in the XML records to records the debug information inside the <code>ir.logging</code> table.

##### Javascript

Adding <code>debugger;</code> in your code will act like an ipdb in Python but the debugger will be displayed on the browser.