## Upgrade Process (Functional)

1. [Upgrade Request - SH](#upgrade-request---sh)
2. [Upgrade Request - SAAS](#upgrade-request---saas)
3. [Upgrade Request with Referrer](#upgrade-request-with-referrer)
4. [Failed Upgrade Request](#failed-upgrade-request)
5. [Report a standard general bug](#report-a-standard-general-bug)


### Upgrade Request - SH

1. Complete the missing description of the task:
    - All modules covered by Maintenance
    - All modules still needed: Info to get from the client
    - Github: Follow the instructions for SH [here](Upgrade-Process#find-the-code-of-the-project)
    - Sh: In incognito mode ⇒ To the Database URL, add **/_odoo/support** ⇒ Project Page ⇒ Impersonate someone ⇒ Settings ⇒ Add yourself and Set as Admin ⇒ Copy & Paste SH URL ⇒ Log-out
    - Dedicated BA (if available) Customer Form ⇒ Task (smart button) ⇒ Group by Project ⇒ List view ⇒ Quickstart ⇒ Look for the Assignee ⇒ Business Analyst
    - Upgrade request status: From the [Upgrade platform](https://upgrade.odoo.com/web#action=150&model=upgrade.request) ⇒ Search for Contract number ⇒ Status
    - Link: Paste link of the upgrade from above
    - Additional information: Old dev there might have been. The same path, then Dedicated BA. Check if the maintenance is paid.
    - Tags: Amount of loc (<2000, 2000<X<10.000, >10.000)

2. Assign yourself as reviewer of the task.

3. Set the tasks as Blocked / Ready :<br/>
    An upgrade can be blocked for many reasons, check:
    - No developments should be in progress for the customer.
    - The customer pays for Maintenance.
    - The should not be a Referrer in the Subscription. If there is, they should handle the upgrade.
    - TODO-WIKI review other cases.

4. If everything is okay, send an email to the customer to let him know the upgrade process has started.
    - Get info about staging branches: The customer should have at least 2 staging branches available, one for test purposes on the current version and another one for the upgraded version. Make sure the available branch slots can be used and rebuild whenever necessary and that the customer is not making tests that can be lost.
    - Mail template: ***PSBE Upgrade - Upgrade start***

5. When a **technician is assigned to the project**, send an email to the customer to let them know:
    - Discuss deadlines with the developer and inform the customer. (TODO-WIKI check if in this step)
    - Mail template: ***PSBE Upgrade - Technician assigned***

6. When **internal testing has started**, send an email to the customer to let them know:
    - Mail template: ***PSBE Upgrade - Internal testing start*** (TODO-WIKI no template yet)

7. Test the database, make sure you test:
    - Normal workflows (Sales - CRM - Purchase - Accounting)
    - Mail templates
    - Website
    - TODO-WIKI add more things considered necessary

8. Create one ticket on [PSBE Custom Upgrades Issues](https://www.odoo.com/web#action=333&active_id=4157&model=project.task) for each issue you find:
    - Assign the upgrade task as the parent task of the issue.
    - Explain the issue with as much detail as you can (you can provide screenshots and videos).
    - Assign the ticket to the developer.

9. Do the follow up of the issues and close them when fixed.

10. When the database is **ready to test by the customer**, send an email to let them know:
    - Remind the process of creating issues.
    - Inform about deadlines
    - Mail template: ***PSBE Upgrade - Customer testing***

11. Tickets created by the customer will be automatically assigned to the Reviewer. <br/>
    Review the tickets created by the customer.
    - Is it standard?
    - Is it related to the custom code? 
    - Is it related to their data (new records, translations, ...) ?
    - Request more information if needed.
    - Assign to the developer if necessary.

12. Do the follow up of the issues created by the customer and close them when fixed.
    - Mail template: ***PSBE Upgrade - Upgrade ticekt fixed***  (TODO-WIKI no template yet)

13. Remember to check: account lock date, re-send upgrade report to the customer.

14. When all tickets are fixed, the database is ready to go into production. <br/>
    Remind the deadline to the customer and schedule a date for the upgrade with the tech and the customer.

15. Things to take into account when choosing a date and time:
    - The Upgrade should be done on weekdays (Monday to Friday).
    - The Upgrade should be made within working hours (8am- 18pm). This means the whole upgrade process should be inside those hours, if an upgrade takes 3 hours, it cannot start at 17, it should start at most at 15.
    - During the upgrade process, the Reviewer (and the BA if there's one for the customer)  must be available.
    - Risks of not doing the upgrade during working hours: 
        - If any issue occurs during the upgrade, technical people won't be available. Database could have to be rolled back.
        - If there's any problem in the database, they won't be handled until the next working day.

16. The day of the upgrade:
    - Remind the customer the upgrade will be done, and the service will be unavailable for a few hours. <br/>
        Mail template: ***PSBE Upgrade - Production upgrade begin*** (TODO-WIKI no template yet)
    - Be available in case there's any inconvenience.
    - Take a look at the upgraded database and let the customer know it has been succesfully upgraded and they can use it again. <br/>
        Mail template: ***PSBE Upgrade - Production upgrade ready*** (TODO-WIKI no template yet)
    - Set the upgrade task as "Done". All the subtasks should be closed (Done or Cancelled).

17. Stay available for urgent fixes and enjoy the good work done.


### Upgrade Request - SAAS

1. Complete the missing description of the task (Similar as in SH - Don't fill Github or SH urls).
2. **If the DB stays in SAAS**, transfer the project to India:
    - PSBE Custom Upgrades ⇒ PSIN Custom Upgrades.
    - Tags: "Team BE-IN", "saas".
    - Time of the project.
    - Ping Jinal Patel (jip).
    - Email the client.
3. **If the DB is moved to SH**:
    - Continue with the second point of [Upgrade Request - SH](#upgrade-request---sh)


### Upgrade Request with Referrer

1. Contact the Referrer to give them an update on what is happening.
2. Contact the sales of this customer to make sure that it's the Referrer who receives the money and not Odoo.


### Failed Upgrade Request

- Ping *@Dhawal Limbuwala (dli)* on the upgrade request ticket in the project AND sent the upgrade request link. <br/>
    Ping example:<br/>
    > Hello @Dhawal Limbuwala (dli) <br/>
    > Could you please you assign someone to fix this upgrade request that has failed? <br/>
    > <br/>
    > Here is the link to the upgrade request: ---- LINK ---- <br/>
    > <br/>
    > Thank you very much, have a nice day.
- Put the project in “Upgrade Issue”.


### Report a standard general bug

- Projet > Help > Create a ticket
- Expected behavior VS. Actual behavior (v14 VS. v15)
- Ticket template: 
    >**Title**: Regression [v.X -> v.X]: XXX <br/>
    > Behavior on v.X <br/>
    > XXX <br/>
    > <br/>
    > Behavior on v15.0 <br/>
    > XXX <br/>
    > <br/>
    > See attachments for more info. <br/>
    > <br/>
    > Linked customer issue:  XXX <br/>
