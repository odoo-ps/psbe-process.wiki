### From Saas to Odoo.sh
Only the platform change.

**/ ! \ We can only migrate a MAJOR version to Odoo.sh ( 14.0, 15.0, 16.0, ... ) not the minor one 15.1, 15.2 .. **

Also valid if it's a database creation from scratch.

+ Customer must have Odoo.sh on his subscription
+ Create a **task in "Ps - BE Quickstart" stage Spec Review**
  + Add the subscription and your Github account, complete the customer field
  + **Set Sales Order Item and Parent Task**
  + Check the  "No Count As Dev Hour" boxe on Extra Info tab 
  + / ! \ Specify if the customer had a custom domain name linked to their Saas database
  + Add the number of worker and staging needed
  + Don't forget the wanted localisation ( America, Europe, Asia ) 
  + DO NOT assign yourself
+ We create the Odoo.sh project
+ You test
+ The customer test
+ We schedule a day for the change of platform 


###### FAQ
+ **How long does it take?** 
  + 1-2 weeks for everyone to test.

--------

### From Saas to Odoo.sh for Techs

+ Create the repository and Odoo.sh project
+ Transfer existing devs from ps-custom
+ Make sure the client has tested
+ Schedule a go live date

Follow the step-by-step [guide](https://github.com/odoo/ps-custom/wiki/Platform-change-:-from-SaaS-to-Sh). 
