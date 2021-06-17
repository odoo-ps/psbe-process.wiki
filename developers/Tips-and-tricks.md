# Tips and tricks

In order to develop more efficiently and not waste time, here are a few tips and tricks on how to find information, debug, etc...

## Find information

##### Find XML-ids

The fastest and easiest way to find a view's xml id is to navigate to it and access the little bug on the top right.

![bug logo](imgs/bug.png)

If it is a view, find the <em>Edit view</em> button. It is in French here, but you get the idea.

![edit view button](imgs/edit_view.png)

and then you will find the external xml id in the wizard that pops up

![xml id](imgs/external_id.png)

If it is **not a view**, you can access the XML-id by looking inside the <em>Metadata</em> section instead of the <em>Edit view</em> section. This should be located above the <em>Edit view</em> section.

##### Find a model

The easiest way to find the model of a record is to look in the url when you are on a view linked to the model you are looking for.

![model](imgs/model.png)

##### Find fields in a model

There are two ways to find the fields of a model. The first one is to look directly inside the model .py file by searching through the odoo code. Usually you can find it with <em>CTRL + SHIFT + F</em> with the search term <em>_name = 'modelname'</em>

The second way is to search through the Odoo interface by typing <em>Models</em> on the main menu and accessing the <em>Models</em> section inside the <em>Database Structure</em> section

## Debug

### Python

#### Adding breakpoints in the code and debugging in the console: (i)pdb
Adding <code>import ipdb; ipdb.set_trace()</code> at the line where you want the debugging to start will launch the debugger in the terminal when the system reaches this line. If you installed the Python addon suggested [here](PS-Tech-Presentation#vs-code-addons), you should be able to just type <code>ipdb</code> and a code snippet should be shown, just press enter and the whole line will be automatically added.

When running the <code>ipdb</code>, make sure to add <code>--limit-time-cpu 999999999 --limit-time-real 999999999</code> if you will spend some time inside the <code>ipdb</code>. Otherwise, the terminal will break and you will have to kill it.

For more information on how to use the <code>ipdb</code>, you can visit this [link](https://xxx-cook-book.gitbooks.io/python-cook-book/content/Debug/ipdb.html)

#### Debugging in a GUI: VSCode debugger
Add a `launch.json` with the following content to the folder `.vscode` in the root of local clone of the repository your working on: 
```javascript
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Odoo: Empty DB",
            "type": "python",
            "request": "launch",
            "program": "<$ODOO_ROOT>/odoo/odoo-bin",
            "args": ["--addons-path=${workspaceFolder}/,<$ODOO_ROOT>/odoo/addons,<$ODOO_ROOT>/enterprise,/<$ODOO_ROOT>/design-themes",
                     "--upgrade-path=<$ODOO_ROOT>/upgrade/migrations",
                     "-i", "<$CUSTOM_ADDONS>",
                     "-d", "<$EMPTY_DBNAME>"],
            "console": "integratedTerminal"
        },
        {
            "name": "Odoo: Production Data",
            "type": "python",
            "request": "launch",
            "program": "<$ODOO_ROOT>/odoo/odoo-bin",
            "args": ["--addons-path=${workspaceFolder}/,<$ODOO_ROOT>/odoo/addons,<$ODOO_ROOT>/enterprise,/<$ODOO_ROOT>/design-themes",
                     "--upgrade-path=<$ODOO_ROOT>/upgrade/migrations",
                     "-u", "<$CUSTOM_ADDONS>",
                     "-d", "<$DEV_DBNAME>"],
            "console": "integratedTerminal"
        }
    ]
}
```

All fields inside square brackets (`<>`) need to be filled according to your local setup. After that you can use the VSCode debugger. First, you choose one of the profiles. You can set breakpoints directly in your code by clicking directly left of the line number. After choosing one of the profiles (`Odoo: Empty DB` or `Odoo: Production Data` if the template from above was used), you can start the debugger by pressing `F5`. When the debugger is running it can be stopped by pressing `Shift` + `F5`. After a code change, the debugger can be restarted by pressing `Ctrl` + `Shift` + `F5`.


### XML

Use <code>raise Warning()</code> in order to display information on your screen, a bit like a <code>print</code> in Python or <code>console.log</code> in Javascript but in a Warning popup. You don't need to import anything. Note that this is only useful for crons (i.e. ir.cron), server actions (i.e. ir.actions.server) and base automation (i.e. base.automation)

You could also edit the <code>def safe_eval</code> method by adding an <code>ipdb</code> in order to debug locally. Or you could use <code>log(message, level='info')</code> in the XML records to records the debug information inside the <code>ir.logging</code> table.

### Javascript

#### Adding breakpoints in the code
Adding <code>debugger;</code> in your code will act like an ipdb in Python but the debugger will be displayed on the browser.

#### Using Developer tools
In order to be able to use Chrome/Firefox developer tools to set breakpoints, you need to activate debugging with assets (The Gorilla-option if the Chrome plugin is used). After that (conditional) breakpoints can be set directly in the developer tools in the file your debugging.