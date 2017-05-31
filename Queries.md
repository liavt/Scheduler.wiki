# Queries

On your control panel, the first row of the schedule specify times. However, putting the word `KEY` allows you to put queries. The first cell in the time row MUST be the word `KEY`.

A `KEY` column doesn't specify mods. Instead, you specify *queries.* Queries allow you to specify which student goes where.

Queries are denoted like this:

`[~ if inverted][name]:[range]`

and separated by `&`.

For example, to have all students in cohort **foo** be on a certain row, you would type:

`cohort:foo`

To have all students in cohorts that start with a letter from a to f, you would type:

`cohort:a-f`

## Query types

There are currently 5 type of queries you can do:

| Name      | What it does                  |
|-----------|-------------------------------|
| cohort    | Checks a student's cohort     |
| group     | Checks a student's groups     |
| lote      | Checks a student's lote       |
| firstname | Checks a student's first name |
| lastname  | Checks a student's last name  |

## Ranges

All queries except for `group` can take in a single parameter, or a range. A single parameter will only match that, while a range is specified by `-`.

For example, to specify `a` through `e`, you would type `a-e`. To specify `foo` to the letter `h`, you would type `foo-h`. This can be quite versatile.

Here are some examples using the `lote` query:

| What to look for       | Query         |
|------------------------|---------------|
| Everyone in Spanish    | lote: S       |
| Everyone in French 2   | lote: FII     |
| Everyone in French 1-3 | lote: FI-FIII |


## Multiple Queries
### Different types
To have queries of different types, you will need to add an ampersand (&) and then another query.

For example, to match everyone in cohort `foo` and groups `1-7` you would do `cohort:foo&group:1-7`

There is no limit to how many commands you can add.

### Same types
You can have multiple queries of the same type. It will add themselves.

For example, to match everyone in groups 1-7 and also group 13, you would do `group:1-7&group:13`

## Inverting queries
You can also invert queries. To invert, you add a tilde (~) to the front of it.

For example, to match everyone that is NOT in group 1, you would type `~group:1`.
