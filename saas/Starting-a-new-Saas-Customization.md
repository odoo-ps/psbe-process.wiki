# Complete a Saas Customization Project - Tutorial

## Read the task specifications

First and foremost, start by reading the specifications of the task you have been assigned to, i.e. the functionnal **AND** technical analysis. It is important that you have a good understanding of what is required and expected from you. It is as important as adding concrete to a building; without understanding everything, the whole development might fall apart.

## Determine the type of development

If it is not specified in the task description, you can find this information under the <em>Extra info</em> tab. Is the field <em>Has Odoo.sh</em> ticked?

- SH <br>
Client has its own instance of odoo linked to a repository managed in https://github.com/odoo-ps Every push to the client repository triggers a build in their odoo.sh instance. Note that those repositories are owned by Odoo.
We use SH when development time >10h (report customization excluded) or when using Python cannot be avoided. 
<br>

- SaaS <br>
Instances/databases are managed by Odoo in a single codebase (for historical reasons). The idea there is to do as little customization as possible. The only customizations possible are the ones that can be achieved entirely in the database. This is done via the “zip” import functionality of the modules. SaaS modules **cannot** contain Python code (except for the <em>__init\__.py</em> and <em>__manifest\__.py</em> files) as it will not be loaded into the client's DB. If the <em>base_module_import</em> standard module is not present in the DB, it must be installed on the DB in order to allow the modules to be imported from the interface.
For tracking purposes, all developments are saved on https://github.com/odoo-ps/psbe-custom (which is the successor of https://github.com/odoo/ps-custom)

Note that the database might be hosted on the customers' server, by them. In this case, they don't pay maintenace fees and if they need support after the developement, they need to pay for it. Redirect them (or the BA) to the maintenance team.

## Login to the client's database and set up your environment

- SH <br>
The DB's URL can be found in the task description. Copy it and add <em>_odoo/support</em> to it. Here is an example: https://odoo-ps-psbe-groupe-voltaire.odoo.com/_odoo/support <br>
Arrived on this page, login with your Odoo account:
Email: <em>Trigram</em>
Password: <em>Odoo password</em><br>
Access the <em>Project page</em> and, if you have not already been added to the project, impersonate someone and add yourself. To add yourself, locate the <em>Settings</em> tab in the navigation bar and add your Github username under the <em>Collaborators</em> section. Do not forget to change your type of user to <em>Admin</em>.<br>
Generate a DB dump by going to the staging branch > Backups > Create Backup and follow the steps. <br>

- SaaS <br>
Locate the DB's URL and add one of the following to it:
<em>/saas_worker/dump.dump</em> (to be used with pg_dump) or
<em>/saas_worker/dump.sql</em> (retreives only the .sql file) or
<em>/saas_worker/dump.zip</em> (provides a filestore)
Here is an example: https://ict-pro-group.odoo.com/saas_worker/dump.zip <br>
Then create a database and load the dump located inside the zip folder. There are two ways of doing this.
    <ol>
        <li>Through the database manager. Just add <em>/web/database/manager</em> to your localhost URL<br> and hit the <em>Restore</em> button.
        Note: A server must be running to access the DB manager
        </li>
        <li>
        With the psql commands <br>
        <code>createdb $db_name</code><br>
        <code>psql -d $db_name < dump.sql</code> or
        <code>pg_dump -d $db_name dump.dump</code> if you have the dump.dump
        </code>
        </li>
    </ol><br>

- Both <br>
In both cases, the DB must be sanitized in order to disable functionnalities that we don't want (e.g. emails, crons, etc...). To do that, you can run the following script <br>
<code>DELETE FROM ir_config_parameter WHERE key = 'report.url';</code>
<code>DELETE FROM ir_config_parameter WHERE key = 'database. enterprise_code';</code>
<code>UPDATE ir_cron SET active = 'f';</code>
<code>UPDATE ir_config_parameter SET value='2050-01-01' WHERE key = 'database.expiration_date';</code>
<code>UPDATE ir_mail_server SET active = 'f';</code>
<code>DELETE FROM ir_config_parameter WHERE key IN ('ocn.ocn_push_notification','odoo_ocn.project_id', 'ocn.uuid');</code>
<code>UPDATE ir_module_module SET state='uninstalled' WHERE name ilike '%saas%';</code>
<code>DELETE FROM ir_ui_view WHERE name ilike '%saas%';</code>

Run the following command to change the login details to admin/admin
<code>update res_users set password='admin', login='admin' where id=2</code>

## Generate a module

**IMPORTANT**: Do not forget to create your own branch.

The simplest way to generate a module is to run the scaffold command:
<code>./odoo-bin scaffold <em>your_module_name</em> <em>location</em></code>
Alternatively, you can create the folders and files yourself, just make sure to not forget anything.

Your module should be named to match the following format: 
<code><em>client_name_module_functionality</em></code>

When using the scaffold, make sure to clean the files as a lot of code is not needed (demo data, comments, etc...)

## Load a module into the db

Start the server and add <code>-i client_name_module_functionality</code> to install the module. If it's already installed, use <code>-u</code> instead of <code>-i</code> to update it.
For example: <code>./odoo-bin --addons-path=addons,<em>path to the enterprise</em>,<em>path to the module</em> -d db_name -i client_name_module_functionality</code>

You are developping but you don't know where to find the information you seek? I'll meet you [here](Find-information)

## When your development is done

First thing to do is to **squash** your commit. Do **not** push all your commits, squash them and push only one (per functionality). This will be easier to review and merge. You can find the [Commits guidelines here](Commits-message-guidelines) Second thing to do is make sure you following the [Development common practices](Development-common-practices) before pushing.

When all of that is done, push your code to your remote Github branch, this will trigger an automatic build (for SH projects). Tests will run, it usually takes about 15 minutes so be patient and do something else while waiting.

When the branch is green (i.e. all tests passed), create a pull request on Github and add the <em>psbe-reviewers</em> to the list of reviewers. They will review your code and come back to you as soon as possible. In the meantime, notify the Business Analyst (BA) that the development is ready to be tested. If the branch is red, fix the tests until they are green. If you struggle with them, seek help from your colleagues.

For Saas projects, start by running the following command in order to determine if there are no bugs with your module. Attention, a server must be running when this command is executed.

<code>./odoo-bin deploy --login admin --password admin <em>path_to_your_module</em></code>

When this is done and everything works, you must provide the BA with a .zip folder with the module in it as they don't have access to the Github repository.
The hierarchy of the zip folder must be:

<em>zipfoldername</em>.zip
\-------- <em>module</em>
\-------------<em>files</em>

## Change requests

Sometimes, the client might change their mind and want less/more development. In this case, it is your responsibility to estimate the time it will take to develop these changes. **No change requests** are accepted after the task has been moved to <em>done</em>. If they wish to add/remove something after the task has been set to <em>done</em>, a new task must be created by the BA.

## When your development is ready to be merged

Before doing anything, make sure that you squashed your commits and you have only one. This can be checked with <code>git log</code>. After that, you can checkout to the staging branch and cherry-pick your commit on it with <code>git cherry-pick <em>commit_id</em></code> and they push. If your branch and the staging one have different histories, you need to rebase them. When the development is on the staging branch, notify the BA who will retest the development.

You can do the same steps when merging the staging branch and the main one.

Note: if the module does not appear in the apps list, toggle the debug mode > apps > update apps list > install module

## (ex)Terminate the development

When you have the BA's confirmation that everything is ok and the development is on master, make sure that all your timesheets have been added to the timesheet list on the task and notify the BA that the task can be moved to the <em>Done</em> state.

## After it has been set to Done

**Never** modify the module from that task again as you cannot timesheet anymore. If a modification is needed, redirect the BA to the maintenance team.
