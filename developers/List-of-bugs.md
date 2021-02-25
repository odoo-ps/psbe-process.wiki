# Recurring bugs

Most probably, when starting at Odoo, you will encounter a lot of bugs newcomers face when joining Odoo. This is why this list has been created, before spending hours trying to understand why X or Y does not work, have a look at this link. I can almost guanrantee that you will face one of these bugs.

## Python/XML

#### Odoo Version

<code>CRITICAL db_name odoo.service.server: Failed to initialize database db_name.</code>

or even

<code>INSERT INTO "ir_model_data" ("id", "create_uid", "create_date", "write_uid", "write_date", "date_init", "date_update", "model", "module", "name", "noupdate", "res_id") VALUES (nextval('ir_model_data_id_seq'), 1, (now() at time zone 'UTC'), 1, (now() at time zone 'UTC'), '2021-01-05 10:09:21', '2021-01-05 10:09:21', 'ir.module.module', 'base', 'module_account_analytic_default_purchase', true, 901) RETURNING id
ERROR: column "date_init" of relation "ir_model_data" does not exist
LINE 1: ...e_uid", "create_date", "write_uid", "write_date", "date_init...</code>

Did you get anything similar to this when trying to run your server? Well, you most probably ran the server whilst your Odoo community and/or enterprise repositories have a different version than the db you are trying to launch. <code>git checkout <em>version</em></code> will save you.

#### My view does not show up!

Make sure all *.xml files are added inside the <code>__manifest\__.py</code> file! Not adding them will result in them not being loaded. Also, make sure you import them in order of dependence. If file A depends on the data implemented in file B, make sure to declare file B before file A.

#### New python file not loading

Make sure to add every *.py file to the <code>__init\__.py</code> file of their folder and then import the folder inside the global <code>__init\__.py</code> file.

#### References: model not found or ID not found

Are you sure it is the correct model name? Are you sure it is the correct ID? Did you add the module name before the id (e.g. <code>base.view_partner_form</code>)? 
Note: in some cases, you need to express the model name in the following format: <code>base.model_res_partner</code>. This is usually done in XML when using the <code>ref</code> attribute with the <code>name="model_id"</code> attribute.

#### Cannot see new model 

If you created a whole new model, chances are that you cannot see it in the database even though you did everything right. This is most probably due to the access rights. You must add a security file with access rights for your new model.

#### I cannot see my module / modifications!

Don't forget to run your server with the <code>-u</code> parameter to update the module code in the database.

#### My XML is not updating

Whenever you wish to update an XML record/template, make sure it is not in a <code><data noupdate="1"\></data></code> tag. Doing so will not update (shocking :o) the record. You must add the <code>noupdate</code> attribute only when you don't want the template/record to be updated once it's in the database. 

#### Order in manifest file

As mentioned above, make sure to respect the order of the files when adding them in the manifest file. Have a look at the <em>My view does not show up!</em> section for more explanations.


#### I cannot see the "Upload" menu

Don't forget, in order to be able to upload a module, the <em>base_import_module</em> must be installed on the DB. 


#### My ir.actions.server is not working

Do you make a call to a python method? You most probably need to add <code>action = </code> before your line. This will trigger a return statement and will return the <code>action</code> variable.

#### Address already in use

Make sure you are not running two instances of the server. You can kill the other instance with one of the following commands <code>lsof -ti tcp:8069 | xargs kill</code> or <code>pkill python</code>

## SH

#### Error 500 on SH?

This is most probably due to the XML files being update but not the Python ones. To solve this, access the SH shell and update your module with the <code>odoo-bin</code> command. If you wish, you can add the <code>--stop-after-init</code> to stop <code>odoo-bin</code> once it's done.

#### I cannot see my module on SH

Whenever you merge your development branch with the staging one and the module was not already present, chances are that you do not see the it in the app list. To make it show, you must be in debug mode. If you don't already have the Odoo Extensions, you can find them [here](PS-Tech-Presentation#chrome-addons). Once in debug mode, go to the <em>Applications</em> module and you will find <em>Update the App list</em> in the navigation bar on the top. Use it to refresh the list. Now search for your module and it will show up!

#### I still cannot see my module on SH

If you have done what is explained in the last point and you still cannot see your module in the app list: are you sure you development is available on the branch you are working on? If you are unsure, you can check on the shell interface available from the branches' navigation bars.

#### I cannot see my branch on SH

Have you pushed your branch from your local to your remote? If so, does it appear on Github? If yes, this is most probably due to the branch not being delivered to SH. To fix this issue, go to <code>Github repo > settings > webhooks</code> and deliver the last one.

#### I cannot access the SH project

If you cannot see the SH project in your list, you have not been added to the project. You can either ask someone you know is in the project to add you as admin or you can add yourself by accessing the DB and adding <code>/_odoo/support</code> at the end of the URL. This will give you access to the developer portal of the DB from where you can access the Project Page. Once on the project page, impersonate someone then go to <code>settings > collaborators</code> and add your Github username and set yourself as admin.
This only works with the production URL, not with the staging or development ones. If you do not have the URL, ask the BA to provide it and if for some reason you cannot find the URL, you can access any SH project from <code>odoo.sh/_odoo/support</code> but it is not recommended as it will load all projects on SH and thus take a lot of time.