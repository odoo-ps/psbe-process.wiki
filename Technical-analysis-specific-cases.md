### Backport of module from new versions

1. Challenge the Business Analyst/Sales/Customer to migrate. It is Odoo policy to push for staying standard and migrating. Why pay 50 hours of dev that will be thrown away after migration, and potentially make migration very difficult? Bad idea, as much as possible, push to migrate to the new version

2. Check what has to be backported, is it a very small thing, are you are very confident it's easy to backport. In that case you can estimate (those will probably be very very rare cases)

3. Spend one hour trying to backport. Install it on a db, try to correct tracebacks. If you succeed, well the work is pretty much done. If after one hour it's still not working stop and ..

4. ..tell the customer we will not backport, we can only start from scratch. 

5. If they agree, ask the BA for specifications of what they need and analyse it as a normal task.

6. If they refuse all of the above, contact your superior.


### Code review
For code review, you need to get ahold of the module code. If it's a free module you can download it off the Odoo App Store. If it's not free, ask MVA to send you the module.

The process has changed so please read carefully:

1. First look at what the module does, check with the Business Analyst that it does what the customer needs. If not, the module is refused

2. Start reading thought the code. You can immediately see if you find enormities that would disqualify this code. Bad code is easy to spot, or you might just notice something that you know will be a problem. Ask yourself this: Would I maintain this code? If the answer is no, the module is refused

3. Based on the customer's need ask yourself this other question: Would I use and mofiy this code or start from scratch? If you would start from scratch, the module is refused

4. Install it on a branch of the customer sh project. If the customer is not yet on sh, use the project psbe-partner-requests. Check if everything seems ok. If the branch is red 2 cases:
* it comes from an error in the module => refused
* it comes from a test failing => ok but tests will need to be corrected, so allow time for that in estimate for code review

5. If the module is not too big, and you did all these steps and feel like this is maintainable code, the review is done. The number.of lines and maintenance cost are visible on the app page on the app store. If you feel the module is too large to be validated in the hour, hour and a half you spent, use odoo-bin cloc to estimate the time for a full review as app page doesn't discriminate between python, xml, etc.

6. If you validated or refused the module task goes in "functional testing" 

7. On the partner-project, add a commit to specify the result of your test as so:
![](https://user-images.githubusercontent.com/42338102/97451235-d73c1e80-1933-11eb-845f-6ca8d2f24af0.png)

### Project psbe-partner-requests

This project is for us at PS tech to do some tests without having to waste time creating a trial project. If you use it for something, put your trigram in your branch so people don't mess with it. If you use to test third party apps, name the branch with the tech name of the module. Use commits to give your feedback on the module. For instance if you commit that the module is bad and will not be maintained or reused, it saves time for someone else the would have to analyse this module and it will be displayed on the branch in odoo.sh and github.


If there needs to be a full review, it goes in "waiting for client go" 

### Cloc Tool from odoo-bin

1. use the tool 'cloc' from odoo on the module. It will return the number of lines and files types.

```
$ odoo cloc -v -p my_module
```

2. you will get a result with the number of lines per file like so:
```
Odoo cloc                                                                 Line   Other    Code
----------------------------------------------------------------------------------------------
user_recent_log                                                            217      30     187
    user_recent_log/models/user_log.py                                      63      11      52
    user_recent_log/views/user_activity_view.xml                            54       5      49
    user_recent_log/static/src/js/user_menu_custom.js                       29       4      25
    user_recent_log/static/src/js/custom_rpc.js                             30       6      24
    user_recent_log/security/user_log_security.xml                          18       0      18
    user_recent_log/views/custom_xml.xml                                     9       0       9
    user_recent_log/static/src/xml/user_menu_template.xml                    8       0       8
    user_recent_log/__init__.py                                              3       2       1
    user_recent_log/models/__init__.py                                       3       2       1
----------------------------------------------------------------------------------------------
                                                                           217      30     187
```

3. You will need to add the number if lines based on the extensions: .py, .xml, .js

4. Code review is estimated as follow:
```
python files       500 lines/per day
javascript files   500 lines/per day
XML files          2000 lines/per day
```
You will get the number of days. For our example:
```
Python     3232 lines => 6.5 days
JS          862 lines => 1.7 days
XML        5785 lines => 2.9 days
Total                   11.1 days
```
5. For maintenance cost, we apply the rule 16 euros/100 lines of code/month. You can find the maintenance cost on the app page.See picture below:
![](https://user-images.githubusercontent.com/42338102/97451655-40239680-1934-11eb-8126-64b4c50b28d2.png)
```
Total 9879 lines
Maintenance fees : 1581€/month