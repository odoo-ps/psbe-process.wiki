# Development common practices

Here are listed the most important development practices. For a complete list of guidelines, you can look [here](https://www.odoo.com/documentation/14.0/reference/guidelines.html)

## EOF

You files must always end with an <em>Enter</em> to have one less line to edit during the next development. Why? To have one less conflict if someone has to extend your development and add code.

## Before each class

Each class must be preceeded with two <em>Enters</em>, to ensure clarity of your code

## Maximum of 100 chars

Each line should not be longer than 100 characters. This might be the less important rule in this least, it is not really enforced and nothing bad would happen if your line is 101 chars long or even 200 as long as it's clear. 

## Many2one

Fields of type Many2one should finish with <em>..._id</em>. This is to represent that this field is linking another model by the id of a record of that model.

## Many2many

Like the previous points, fields of type Many2many should finish with <em>..._ids</em>, notice the 'S' at the end of ids.

## Commits

Your commits must respect a precise format in order to better understand what has been done. <em>Make sure to squash your commits! One commit per feature added</em>
[Here](Commits-message-guidelines.md) is the documentation on how to format them.
