## Doc Migration : Process

### Steps
0. **Stop the developments**
1. **Follow-up by the functional**
    - Write a list of all existing features.
    - Are there still needed by the customer? Challenge him.
    - Is there features now available in standard?
    - What can be improved or cleaned?
      (E.g.: Clean numerous heritages that makes the understanding/maintenance too complicated by regrouping 5 inherited views in 1 (if business logic agreeds))
    - At this stage, you should have a list of all REQUIRED features. 
2. **Ask for a migrated database** (at Standard Migration Team)
    - Depending of the customizations and number of apps of your db, it may takes :
      - a few hours (the running of standard migration scripts has succeeded with no errors)
      - a few weeks (errors have been thrown, your db is queued for manual review) 
    - Waiting for your upgraded db, go on with points 3 and 4.  
    - At some point, you will receive your UPGRADED DB.
     (Download the upgraded db from the migration request task. 
      wget "db link" --tries=0 --continue -O upgraded_db.zip)       
3. **Install your modules on an empty database**
    - Make a template of your db with all required modules installed. (Will help you save time during numerous drop/create).
      - by e.g.: createdb mydb_template -T db_template
    - Case moving from Saas to Sh :
      - Convert fields and models from XML to PY.
      - Rename should just remove the x_ prefix. (Except when field without x_ already exists). 
      - Everything that uses fields should be adapt to use the new name. (E.g.: domains, views, filters, ...)
      - See tools like util.py and custom_util.py. 
      - Convert Server Action from XML to PY with comment (E.g.: #SA756 for server action 756)
    - If everything is working at first time, try again. Are you sure you changed your Odoo version?
    - In case of crash :
      - Install your modules one by one.  
      - Not enough? Inside one module, install with all non Python's files commented 
      - Crash? If it takes less than 5 min, fix it. If not, comment and add a tag for later review
        (E.g.: FIXMEMIG to fix, CHANGEDMIG to log all important changes you've made, ...)
        (Why fixing later? Because it can be solved automatically by another fix somewhere in the code).
      - Fix all you postpone 
    - Regularly reinstall from an empty db if you encoutered crashes. Some bugs may not show up again with just an update of modules. 
    - Clean commented code (either migrate it or delete)
    - Test usual flows according to the feature's list (both developer and functional)
    - Make sure your branch is green on Sh
    - Write tests so that future devs and migrations will be easier to check. (About 1-2 days).
    - At this stage, your branch should be GREEN and your code CLEAN. Everything is WORKING on en EMPRY DB. 
4. **Install your modules on the upgraded database**
    - Check the upgraded db you've received :
      - It should be launchable without your modules. 
        (If not, handle small fixes or ask Standard Migration Team)
      - Is there new apps installed? 
        (Pay attention that extra apps means extra fees. If not necessary, contact Standard Migration Team for case by case solution)
    - Deactivate all custom views. 
      (If 2 views from different modules depends from each others, it will crash during the update of the first one when building the global view (because second module isn't updated yet))
    - Try to install and enjoy multiple fixs
    - [Upload the upgraded db on Sh](Upload-on-Sh) 
    - At this stage, everything is WORKING on the UPGRADED DB. 
5. **Migrate the data**
    - If you created new modules :
      - Create an entry by module on the ir_module_module table and use the migrations folder with pre/post/end prefixed Python files.
    - If you modified existing modules : 
      - Use the migrations folder with pre/post/end prefixed Python files.
    - Migrations folder. How to use it : 
      - Add a folder "migrations" by module (when required)
      - Add a folder by version of upgrade. (12.0.1.2 for Odoo version 12.0 and Manifest version 1.2 (this last one needs to be incremented)) 
      - Make the version on the manifest higher than the actual.
      - Add Python files prefixed by :
        - pre for execution BEFORE the upgrade of the module
        - post for execution AFTER the upgrade of the module
        - end for execution AT THE END of the upgrade of all the modules
      - Python files will after that be executed by alphabetical order. 
        (E.g.: pre-account-move-10.py, pre-account-move-20.py, post-partner.py, end-sale.py) 
      - [Clean sample page](https://github.com/odoo/ps-custom/wiki/Migration-clean-sample-page)
      - [Doc for RD scripts](https://github.com/odoo/upgrade/wiki/How-To)
    - Case moving from Saas to Sh :
      - handle migration of data from x_MODELS to MODELS.
    - Case deleting fields : 
      - Remove fields in the table but also in the views, domains, filters, mails, ...
    - Case Computed/Related stored fields : 
      - For performance concerns, update them in SQL.
    - At this stage, everything is WORKING WITH all the DATAS fixed. 
6. **Tests** 
    - For client testing purpose, ask for an upgraded db with up-to-date data. 
    - Merge the filestore coming from the upgrade with the old principal one (auto merged performed on Sh).
    - Make as tests as possible in collaboration with the functional and the customer. 
    - Don't forget the mail.template, translations, daily flows, website, ...
    - At this stage, everything is FULLY TESTED. 
7. **Dress rehearsal**
    - Make a list of all steps for the day of final migration
    - Test the all migration process and track time to communicate to the client the down time period.
    - Backup
    - Deactivate the crons of the old db (case changing of platform)
    - Now, you're READY TO MIGRATE. 
8. **Stay avalaible** 
    - As everything is online, new bugs will come (check Help project with filter on the subscription during 1 week post production). 
    - Stay available for urgent fixes and enjoy the good work done. 
    
--------------------
    
#### Good to know / Problems you may encounter
- **Studio** customisation are handled by Standard Migration Team.
- Case **v13** :
    - Records from account.invoice have been moved to account.move.
    - Fields with Many2one to account.invoice are now pointing out to account.move.   
      (Handled by Standard Migration Team for integrity constraint respect).
- **%refd** for record reference is interpreted even when commented. -> Temporarily remove the %.
- **Big database** : 
    + is it because of Binary fields that are stocked in the database instead of filestore? 
      (see project Chou) 
- **ids in code** :
    + Always use external id. If the datas have to be moved from one table to another, the ids will change, not the external id.
    + Create the record you need so that you can use it even on an empty db.
    + Create the external id associated to the record on the customer's db before the upgrade request.
    + Or recreate the record and remove the old one by script when the datas are imported in db.
- **Green branch** :
    - Make your branch green will help you save time during the migration!
    - Keep in mind, errors are not shown all at once. If you don't fix the first, you won't know about the second one. 
- **Download upgraded db** : 
    - wget "URL" --tries=0 --continue -O DESTINATION_FILENAME.zip
- Fields and **External id** :
  - Fields with an external id be deleted during the upgrade of modules (as they are supposed to be in a module)
  - Create the external id in the db before asking for the upgrade (will prevent you to have doublons if you create it in your code) 
- Adapt the **requirements** file for missing modules.
