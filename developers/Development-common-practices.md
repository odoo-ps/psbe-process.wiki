# Development common practices

Here are listed the most important development practices. For a complete list of guidelines, you can look [here](https://www.odoo.com/documentation/15.0/reference/guidelines.html). If you follow them, you will most probably have a lot less to fix after your review and the reviewer will save precious time.

## EOF

You files must always end with an <em>Enter</em> to have one less line to edit during the next development. Why? To have one less conflict if someone has to extend your development and add code.

To automatically fix EOF issue consider to set up [pre-commit](#pre-commit).

## Before each class

Each class must be preceeded with two <em>Enters</em>, to ensure clarity of your code

To automatically fix number of empty lines consider to set up [pre-commit](#pre-commit).

## Maximum of 100 chars

Each line should not be longer than 100 characters. This might be the less important rule in this list, it is not really enforced and nothing bad would happen if your line is 101 chars long or even 200 as long as it's clear. 

To automatically fix line width consider to set up [pre-commit](#pre-commit).

## Many2one

Fields of type Many2one should finish with <em>..._id</em>. This is to represent that this field is linking another model by the id of a record of that model.

## Many2many

Like the previous points, fields of type Many2many should finish with <em>..._ids</em>, notice the 'S' at the end of ids.

## Commits

Your commits must respect a precise format in order to better understand what has been done. <em>Make sure to squash your commits! One commit per feature added</em>
[Here](Commits-message-guidelines) is the documentation on how to format them.
Commits can be preceeded with a pre-commit, this is explained a bit further down in the document.

## Module name

The modules should be named following a precise format, they should start with the client's name and be followed by the module they alter. Usually, it would look like this: <em>clientname_module</em>. For example: <em>extensa_sale</em>. However, there might be multiple module you alter, in this case the best thing to do is to replace the <em>module</em> part of the name with a short explanation of what the customization does. For example: <em>lesechos_license_management</em>

## Module version

The version of the module is located in the <em>__manifest\__.py</em> file and should follow this precise format: <em>ODOO_MAJOR.ODOO_MINOR.MODULE_MAJOR.MODULE_MINOR.BUGFIX</em>. It has to look like this: 15.0.1.0.0 where 15.0 describe the full odoo version and 1.0.0 describe the module version.

For most cases, the module version should be treated separately from odoo version, increasing independently along with changes done in the module code (that also means if odoo major version increases, eg. during an upgrade, the module version does not get reset to a lower one, but keeps increasing on its own). There's no strict rule on what versioning scheme to use for the module, the important aspect is that the increase is meaningful and will trigger the necessary platform actions (e.g. odoo.sh will auto-update the module when the version is increased), but if in doubt on what to use, resorting to [Semantic Versioning](https://semver.org/) is in general good advice.

## For rec in self

Most of the time, people forget about adding <code>for rec in self:</code> in their methods. This is not required all the time but it's required for many methods that might be called on multiple instances of the model at the same time. For example, a compute method might be called on all instances of the method because when the records are loaded, the compute method is triggered (note: it is also triggered when it's <em>depends</em> variables are changed)

## Conditions

Most of the time, people tend to write <code>var = False if condition else True</code> instead of just typing <code>var = condition</code>. So, make sure you don't write uselesss code and make sure to minimize it as much as possible.

## Quotes consistency

Stay consistent, if you use single quotes, use them everywhere, if you use double quotes, use them everywhere. 

For example, do not do this:
<code>var = 'hello'</code>
<code>var_2 = "hey"</code>

The only time where you could mix them is if you need another kind of quotes inside current quotes. For example, this is fine <code>"form\[id='id_one']"</code> or in order to avoid this kind of situation: <code>'Hello, I\\' am a developer'</code>.

To automatically fix quotes consistency consider to set up [pre-commit](#pre-commit).

## Pre-commit

Pre-commit helps you to clean code or warn about possible problems. For example, `variable is defined, but never used`, `package is imported, but never used`, `no EOF`, etc. There are even [odoo specific checks](https://github.com/OCA/pylint-odoo/#readme) on your service! Just add pre-commit to your repository once and will assist you with the coding.

```
# install copier on your computer if you still don't have it
python3 -m pip install copier

# or in case it is already installed, upgrade it 
python3 -m pip install copier --upgrade

# navigate to the repo
cd THE_PROJECT

# copy config files to the repo using the template by answering the prompts - if uncertain, go with the default answers
copier copy git@github.com:odoo-ps/psbe-ps-tech-tools.git .
git add --force .gitignore .eslintrc.yml .flake8 .isort.cfg .pre-commit-config.yaml.jinja .prettierrc.yml .pylintrc.jinja .pylintrc-mandatory.jinja .copier-answers.yml.jinja
MSG=":heart_eyes: add pre-commit configs\n\nsee https://github.com/odoo-ps/psbe-process/wiki/Development-common-practices#pre-commit"
git commit -m "$(echo -e $MSG)" --no-verify

# tell pre-commit to check changes before making a commit
pre-commit install

# run pre-commit for all files in a single module
cd MODULE/
pre-commit run --files $(find . -type f)
MSG=":rainbow: pre-commit cleaning\n\nsee https://github.com/odoo-ps/psbe-process/wiki/Development-common-practices#pre-commit"
git commit -a -m "$(echo -e $MSG)" --no-verify 

# run pre-commit once for all files
pre-commit run --all-files
MSG=":rainbow: pre-commit cleaning\n\nsee https://github.com/odoo-ps/psbe-process/wiki/Development-common-practices#pre-commit"
git commit -a -m "$(echo -e $MSG)" --no-verify

# to update the config
cd THE_PROJECT
copier update
```
