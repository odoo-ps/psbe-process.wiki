### Code review
For code review, you need to get ahold of the module code. If it's a free module you can download it off the Odoo App Store. If it's not free, ask MVA to send you the module.

Here is the estimation process:

1. use the tool 'cloc' on the module. It will return the number of lines and files types.

```
$ cloc my_module
```

2. you will get a result like this:
```
-------------------------------------------------------------------------------
Language                     files          blank        comment           code
-------------------------------------------------------------------------------
XML                             50            487            433           5785
Python                          34            855            887           3232
JavaScript                       5            144             14            862
LESS                             3             10              0             71
-------------------------------------------------------------------------------
SUM:                            92           1496           1334           9950
-------------------------------------------------------------------------------
```

3. Use the last column (code). Only keep Python, XML and Javascript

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
5. For maintenance cost, we apply the rule 16 euros/100 lines of code/month
```
Total 9879 lines
Maintenance fees : 1581€/month