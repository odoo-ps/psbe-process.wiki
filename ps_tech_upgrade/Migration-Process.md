## Doc Migration : Process

### Steps
0. **Stop the developments**

1. **Follow-up by the functional**
    - Write a list of all existing features.
    - Are these still needed by the customer? Challenge him.
    - Are there features now available in standard?
    - What can be improved or cleaned?
      (E.g.: Clean numerous heritages that make the understanding/maintenance too complicated by regrouping 5 inherited views in 1 (if business logic agrees))
    - At this stage, you should have a list of all REQUIRED features.

2. **Ask for a migrated database** (at Standard Migration Team)
    - Depending on the customizations and number of apps on your db, it may take:
      - a few hours (the running of standard migration scripts has succeeded with no errors)
      - a few weeks (errors have been thrown, your db is queued for manual review) 
    - Waiting for your upgraded db, go on with points 3 and 4.  
    - At some point, you will receive your UPGRADED DB.
      Download the upgraded db from the migration request task:
 
      `wget "db link" --tries=0 --continue -O upgraded_db.zip`

3. **Install your modules on an empty database**
    1. Make a template of your db with all required modules installed. (Will help you save time during numerous drop/create).
        - by e.g.: createdb mydb_template -T db_template
    2. Check `__manifest__`, dependencies and version:.
        - Sometimes dependencies can be cleaned.
        - Upgrade the version, the new convention for manifest version is: <em><b>ODOO_MAJOR.ODOO_MINOR.</b>MODULE_MAJOR.MODULE_MINOR.BUGFIX</em>. It has to look like this: <b>14.0.</b>1.0.0 where 14.0 describe the full odoo version and 1.0.0 describe the module version. 
    3. Case moving from Saas to Sh :
        1. Convert **fields** and **models** from XML to PY.
            - Create a *model.py* file for every new model or standard model that has fields added.
            - Rename `x_` models by removing the `x_` prefix, and replacing `_` with `.` (except when model without `x_` already exists).
            - Rename fields by removing the `x_` prefix. (Except when field without `x_` already exists).
            - If the models/fields are not in English, you can translate them (it's recommendable to leave a comment next to the model/field with its previous name, so you can find it easily in case there are references to it).
        2. Everything that uses models/fields should be adapted to use the new name. (E.g.: domains, views, filters, ...).
        3. Convert **Server Action** from XML to PY with comment (E.g.: #SA756 for server action 756):
            - Move the Server Action to the corresponding model.py file (create a new file if necessary).
            - Replace call to actions for model method.
            - Pay attention, some Server Actions could have been created to update every model record after a development and might not be required anymore.
            - Migrate Server Actions not declared in the modules if referenced in views/code.
    4. Check **views**:
        - If views are declared in a single file, divide the file into separate files (one file for every model that it contains).
        - For inherited views, check if its references to standard still exist: inherit_id, xpaths, buttons, fields, etc.
        - Don't forget to rename *x_* models/fields [Case Saas to Sh].
    5. Check **reports** and **templates**:
        - If reports/templates are declared in a single file, divide the file into separate files (one file for every model that it contains).
        - For inherited reports/templates, check if its references to standard still exist: inherit_id, xpaths, buttons, fields, etc.
        - Don't forget to rename `x_` models/fields [Case Saas to Sh].
        - Check for bootstrap classes that changed in newer versions, you can find the most relevant [here](Bootstrap-cheatsheet). 
    6. Clean code as much as possible:
        - Clean commented code (either migrate it or delete it).
    7. Migrate every reference to `__export__` module xmlids, into the custom module in a `data.xml` file.
    8. Replace references to *ids* to *xmlids*. Migrate every reference without xmlid or whose xmlid belongs to `__export__` module, into the custom module in a `data.xml` file.
    9. Install your module in an empty db:
        - If everything is working at first time, try again. Are you sure you changed your Odoo version?
        - Not enough? Install with all non-Python files commented.
        - Crash? You can comment and add a tag for later review (E.g.: FIXMEMIG to fix, CHANGEDMIG).
        - Don't forget to fix everything you postpone.
    10. Regularly reinstall from an empty db if you encountered crashes. Some bugs may not show up again with just an update of the modules. 
    11. Test your module:
        - Test every custom view (E.g.: tree, form, calendar, ...): Check that fields and buttons appear where they have to (and if they have invisible, readonly or other conditions).
        - Test every custom report, template: Check fields, bootstrap classes, styles, ...
        - Test that you're able to create/read/edit/delete every custom model/field.
        - Test computed fields.
        - Test Server Actions (E.g.: on create, edit, buttons, ...).
        - Tests crons, security (groups, records rules, access rights) and every other custom development present.
        - Test usual flows according to the features' list (both developer and functional).
    12. Make sure your branch is green on Sh.
        - [Monkey patch](Monkey-patch#patch-classes) tests if needed.
    13. Write tests so that future devs and migrations will be easier to check. (About 1-2 days).
    14. At this stage, your branch should be GREEN and your code CLEAN. Everything is WORKING on an EMPTY DB. 

4. **Install your modules on the upgraded database**
    1. Check the upgraded db you've received :
        - It should be launchable without your modules. (If not, handle small fixes or ask Standard Migration Team)
        - Is there new apps installed?  (Pay attention that extra apps means extra fees. If not necessary, contact Standard Migration Team for case-by-case solution)
    2. Make a template of the upgraded db. (Will help you save time during numerous drop/create).
    3. Migrate the data (More info in the [next point](#migrate-the-data)):
        - Rename records xmlid from `__export__` module.
        - Rename `x_` models/fields [Case Saas to Sh].
    4. Try to install and enjoy multiple fixes.
        - Crash? Fix issues: Use migration scripts to fix data, remove deprecated records, ...
        - Deactivate all custom views.
            (If 2 views from different modules depend on each other, it will crash during the update of the first one when building the global view (because second the module isn't updated yet))
    5. Test your modules and keep enjoying multiple fixes:
        - If required, compare the behavior with the original db.
    6. Check if there are studio_customizations (active and inactive) (E.g.: in views,reports, ...):
        - You can always wait for the customer's feedback when testing to fix them. But if there are just a few and it is an easy fix, it is recommended to do it earlier in the process.
        - Check if the active ones are working fine.
        - If there are inactive studio customizations, try to activate and fix them (only if active in the original db).
    7. [Upload the upgraded db on Sh](Upload-on-Sh).
    8. At this stage, everything is WORKING on the UPGRADED DB.

<a id="migrate-the-data"></a>

5. **Migrate the data**
    - If you created new modules :
        - Create an entry per module on the ir_module_module table and use the migrations folder with pre/post/end prefixed Python files.
    - If you modified existing modules : 
        - Use the migrations folder with pre/post/end prefixed Python files.
    - Migrations folder. How to use it : 
        - Add a folder "migrations" per module (when required).
        - Add a folder per version of upgrade. (`14.0.1.2.0`for Odoo version `14.0` and Manifest version `1.2.0` (this last one needs to be incremented)). 
        - Make the version on the manifest higher than the current version.
        - Add Python files prefixed by :
            - pre for execution BEFORE the upgrade of the module.
            - post for execution AFTER the upgrade of the module.
            - end for execution AT THE END of the upgrade of all the modules.
        - After that Python files will be executed by alphabetical order. (E.g.: pre-account-move-10.py, pre-account-move-20.py, post-partner.py, end-sale.py).
        - [Clean sample page](Migration-clean-sample-page).
        - [Doc for RD scripts](https://github.com/odoo/upgrade/wiki/How-To).
    - Case deleting fields : 
      - Remove fields in the table but also in the views, domains, filters, mails, ...
    - Case Computed/Related stored fields : 
      - For performance concerns, update them in SQL.
    - At this stage, everything is WORKING WITH all the DATA fixed.

6. **Tests** 
    - For client testing purpose, ask for an upgraded db with up-to-date data. 
    - Merge the filestore coming from the upgrade with the old principal one (auto merged performed on Sh).
    - Make as many tests as possible in collaboration with the functional and the customer. 
    - Don't forget the mail.template, translations, daily flows, website, ...
    - At this stage, everything is FULLY TESTED.

7. **Dress rehearsal**
    - Make a list of all steps for the day of the final migration
    - Test the whole migration process and track the time to communicate to the client the down time period.
    - Backup
    - Deactivate the crons of the old db (case changing of platform)
    - Now, you're READY TO MIGRATE. 

8. **Stay available** 
    - As everything is online, new bugs will come (check Help project with filter on the subscription during 1 week post production). 
    - Stay available for urgent fixes and enjoy the good work done. 

--------------------

### Recommendations

- When making modules installable in an empty db:
    - Create one branch for each module.
    - Tackle one module at a time (Migrate code, test, make it green on SH, ...).
    - Create a PR for module, when installable in an empty db, so it's easier for the reviewer.
    - Make all modules installable in an empty db before moving to the upgraded db.
- When making modules installable in the upgraded db, keep the same strategy:
    - Use one branch for each module.
    - Tackle one module at a time (Migration scripts, test, ...)
    - Create a PR for module.
- After everything is merged you can use a new branch for fixes, tags check (E.g.: FIXMEMIG to fix, CHANGEDMIG), feedback from customer, ...

--------------------

#### Good to know / Problems you may encounter
- **Studio** customizations are handled by Standard Migration Team.
- Case **v13** :
    - Records from account.invoice have been moved to account.move.
    - Fields with Many2one to account.invoice are now pointing out to account.move.   
      (Handled by Standard Migration Team for integrity constraint respect).
- **%refd** for record reference is interpreted even when commented. -> Temporarily remove the %.
- **Big database** : 
    + is it because of Binary fields that are stored in the database instead of filestore? 
      (see project Chou) 
- **ids in code** :
    + Always use external id. If the data has to be moved from one table to another, the ids will change, not the external id.
    + Create the record you need so that you can use it even on an empty db.
    + Create the external id associated with the record on the customer's db before the upgrade request.
    + Or recreate the record and remove the old one by script when the data is imported in db.
- **Green branch** :
    - Making your branch green will help you save time during the migration!
    - Keep in mind, errors are not shown all at once. If you don't fix the first, you won't know about the second one. 
- **Download upgraded db** : 
    - `wget "URL" --tries=0 --continue -O DESTINATION_FILENAME.zip`
- Fields and **External id** :
  - Fields with an external id will be deleted during the upgrade of modules (as they are supposed to be in a module)
  - Create the external id in the db before asking for the upgrade (it will prevent you from having duplicates if you create it in your code) 
- Adapt the `requirements.txt` file for missing modules.
