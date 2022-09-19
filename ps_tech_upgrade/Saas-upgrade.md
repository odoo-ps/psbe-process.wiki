## SAAS Upgrades

[SAAS to SAAS Upgrade](#saas-to-saas-upgrade)
[SAAS to SH Upgrade](#saas-to-sh-upgrade)

### SAAS to SAAS Upgrade

1. Go to the database manager: https://www.odoo.com/web/login.
2. Click on your profile icon and select "My Databases".
3. Click on the upgrade icon next to the main database (the one you want to upgrade).
4. In the pop-up message that will appear, you will be given the option to choose:
    - a **TEST** upgrade request, which will give you an upgraded copy of your database for testing.
    - a **PRODUCTION** upgrade request, that will upgrade your live database to the new version, replacing your current live database to the new one.<br/>
        The production option appears only if you already created a test upgrade before.
5. Select the intended version and purpose and click "Upgrade".<br/>
   This will trigger the automated upgrade process which upon successful completion will send you an email with a link to either your upgraded test database or to confirm that your upgraded production database is ready (on the same web address).


### SAAS to SH Upgrade

#### Unlink the domains

1. Connect to the customer [database manager](https://accounts.odoo.com/web/login) as admin (Incognito mode recommended): admin_login + trigram/password
2. Click on your profile icon and select "My Databases".
3. Click on the action settings icon next to the main database (the one you want to upgrade).
4. Select the "Domain Names" option.
5. Save the **domain names** locally for later and delete them from the database.

#### Download the database dump

0. Connect to the database and deactivate the crons. (Remember which ones were active in case it wasn't all of them).
    * OPTIONAL if downloading the db takes time
1. Go to db/_odoo/support 
2. Download dump: db/_odoo/support/dump.zip
3. Note the **Email limit**. You'll need it later.
4. Go back to accounts.odoo.com
5. Rename the saas db (in order to be able to use that name on Sh)
6. Remove the contract (to lock the db)
    1. Go into https://www.odoo.com
    2. Look for the SAAS database in _Subscriptions/Databases/Databases_ and put the field Contract to False.

#### Request the upgraded database

1. Go to the [Upgrade platform](https://upgrade.odoo.com/)
2. Request a new upgraded database. (Subscription code - Email - Database dump - Target version - Purpose: Production)
3. Once finished, download the upgraded dump.

#### Import the database on SH

1. Go to the SH project.
2. Change project name if needed.
3. Import the **old** database dump through the interface into the production branch. <br/>
    The main reason for this is to preserve the filestore as the Upgrade platform removes it for the upgrade request.
4. Import the **upgraded** database dump through the interface into the production branch.

#### Set up the domain (if needed)

1. Open the settings of the production branch.
2. Add the custom domain previously deleted.

#### Unlink SAAS db and link SH db to the contract

1. Go into https://www.odoo.com
2. Look for the SAAS database in _Subscriptions/Databases/Databases_ and put the field Contract to False.
3. Go to the new Odoo.sh  production *_odoo/support* page and trigger a "Ping!" to automatically link the db with the subscription.
4. Check that the correct database is linked to the subscription.
5. Set up the Email limit on the support page (same as it was in the SAAS database).
6. Connect to the DB and check everything is fine.
7. Enable the crons previously deactivated.
