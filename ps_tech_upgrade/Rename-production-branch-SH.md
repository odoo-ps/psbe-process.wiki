## Rename production branch SH

The production branches on SH MUST be named **main**.

Steps to rename a prduction branch (read all the wiki before starting):

0. Make sure the customer is not not using the database. The best moment for this is while an upgrade process is going to production.

1. Create a back-up of the database.

2. Once the back up is finished, create a new branch from the production branch with name: **main**.

3. On Github, set the new **main** branch as the default branch. <br/>
    Github repo ⇒ Settings ⇒ Branches ⇒ Default branch

4. Check staging branches:
    - If any staging branch is in another version (due to an upgrade for example) the database will be lost. To avoid this, create a backup for that branch before moving the production branch to development (step 4) and restore it after.
    - If any staging branch is in Upgrade Mode, exit the mode before moving the production branch to development.
    - If you wanna keep some other staging branch database, create a backup for it.

5. On SH, move the production branch into the Development environment. This will also drop the staging branches.

6. Move the new **main** branch into the Production environment.

7. Restore the last backup created from production into the new **main** branch.

8. Once the restore is completed, move the custom domains from the old production branch into the new **main** production branch and remove them from the old branch.

9. Move the staging branches back to the Staging environment.

10. Once the build of the staging environments is finished, restore the backup of those branches for which you created one.

11. Everything is ready and the new production branch is called **main**. <br/>
    You can remove the old production branch. (Advice: leave it for a few days/weeks in case any issue comes up and a configuration needs to be restored).
