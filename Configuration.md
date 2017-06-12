The configuration file is found in `js/configuration.json` and is required to be a valid JavaScript Object named `configuration`.

# Configuration Options
The configuration object is divided in three parts. The first part handles the general configuration of the test item. The second part is for the explanation/cover story and the third part provides the single test item elements/variables (named also items).

## Part 1: General Configuration
TBD

## Part 2: Explanation & Cover Story
TBD

## Part 3: Item Configuration
property  |  restrictions  |  description
----------|----------------|--------------
name  |  none  |  The displayed name of the variable
variable  |  alphanumeric  |  name of the variable used in formulas
type  |  *input* or *output* |  the CPS variable type
attributes  |  object  | attributes of the variable (see below)
description  |  none  |  a short description of the variable (cover story)