## Sorting Tasks
0. Triggered automatically at creation and when writing on mnt_subscription_id or project_id or display_project_id
1. Based on the subscription field
2. If there is maintenance fee on the subscription, add tags "Maintenance of Customisations" and Team AB
 with AB = salesteam office (BE, IN, US, HK, DU, LU)
3. Move the task to the dedicated project (for customized db) if no one is assigned
4. Create or link the parent to the task
5. Complete the "Assigned to" field with the parent's reviewer (BE only) or the the parent's "Assigned to" field
6. Close parents with same subscription if the version is different AND all subtasks are closed

## Closing Parents
1. Can be called from Action menu on Upgrade Projects tasks only
2. Compare the version in the field "name" with the version on the database form page
3. If different and ALL subtasks closed, the parent is set to Done