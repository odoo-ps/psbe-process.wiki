## Upgrade feature SH

You can find the Upgrade feature on the navigation bar of the production and staging branches. <br/>
The purpose of this feature is to integrate [Odoo SH](https://www.odoo.sh/) and the [Upgrade platform](https://upgrade.odoo.com/) in the same pipeline, so we can work on them together.

### Staging

The way to work on with the Upgrade feature on the staging environment is:

- Create a new branch for the intended upgrade version and move it to the staging environment.
- Go to the `Upgrade` tab in the staging branch.
- Select the version you want to upgrade the database.
- Starts the Upgrade process by clicking on the `Test Upgrade` button.
- SH starts the Upgrade process consisting in 4 stages:
    - **Uploading database**: SH uploads the latest daily backup to the Upgrade platform.
    - **Upgrade process**: Upgrade database to the intended version.
    - **Downloading database**: SH downloads the upgraded dump from the upgrade platform.
    - **Waiting user commit...**: In this stage, the upgraded database is restored and updated upon each commit made to the branch.
- To stop using the feature on the branch, click on the `Exit Upgrade mode`.

> **IMPORTANT**:
> - Only one branch can be in Upgrade Mode at a time (including staging and production environments).
> - Manual backups are ignored. Only the latest daily backup is taken into account to upload to the upgrade feature.
> - Once you exit the Upgrade Mode, the behavior upon new commits of the branch is 'New build'.


### Production

On the production environment the process is similar but triggered in a different way:

- Go to the `Upgrade` tab in the production branch.
- Select the version you want to upgrade the database.
- Commit the upgraded code to the production branch. The commit triggers the process.
- SH starts the Upgrade process consisting in 6 stages:
    - The database becomes unavailable.
    - **Dumping database**: A backup is created with the latest data of the database.
    - **Uploading database dump**: The backup dump is sent to the upgrade platform.
    - **Upgrade process**: Upgrade database to the intended version.
    - **Downloading database**: SH downloads the upgraded dump from the upgrade platform.
    - **Restoring dump**: The upgraded database is restored and updated.
    - **Updating database**: The database is updated to the latest code.

> **SUMMARY**:
> - In the Upgrade tab, select the new version and click "Start upgrade".
> - Commit the upgraded code.
> - Wait for SH and the upgrade platform to do everything.
> - Take a look at the upgraded database and let the customer know.