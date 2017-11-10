The configuration file is found in `js/configuration.json` and is required to be a valid JavaScript Object named `configuration`.

# Configuration Options
The configuration object is divided in four parts. The first part handles the general configuration of the test item. The second part is for the explanation/cover story, the third part for a final message and the fourth part provides the single test item elements/variables (named also items).

property  |  description
----------|-------------
properties | general properties of the item
explanation | intro/cover story/ explanation
final | final/end message
items | variable definitions of the complex system

## Part 1: General Configuration

property  |  restrictions  |  description
----------|----------------|--------------
limits | - | object including limits
limits.rounds | integer | number of rounds (obligatory)
limits.time | integer or null | overall time limit in seconds
limits.tpr | integer or null | time limit per round in seconds
approve | none | label of the submit button

## Part 2: Explanation & Cover Story
This part of the object supports multiple subsequent pages. Each `explanation` object is a single page and is hence stored in an array. The test (and all limits) starts after the final page is closed.

The following properties are valid for each object (at least one is required).

property  |  restrictions  |  description
----------|----------------|--------------
header | none | the headline of the explanation page
image | URL or null | an image that can be attached to the message body
description | none | the text/message body
approve | none | label of the approve button


## Part 3: Final message
This message is shown when a *global limit* is reached and the item ends.
Properties are similar to those of the explanations:

property  |  restrictions  |  description
----------|----------------|--------------
header | none | the headline of the final message
image | URL or null | an image that can be attached to the message body
description | none | the text/message body
approve | none | label of the finish button

## Part 4: Item Configuration
Item objects are situated in an array. Items are proceeded according to the order (from top to down) in the configuration file. Each item has the following properties:

property  |  restrictions  |  description
----------|----------------|--------------
name  |  none  |  The displayed name of the variable
variable  |  alphanumeric  |  name of the variable used in formulas
type  |  *input* or *output* |  the CPS variable type
attributes  |  object  | attributes of the variable (see below)
description  |  none  |  a short description of the variable (cover story)

### Item Attributes
Item attributes describe specific properties of an item:


property  |  restrictions  |  description
----------|----------------|--------------
default | numeric | the default/start value of the variable
min | numeric or *null* | if existent: the minimal value of the variable
max | numeric or *null* | if existent: the maximal value of the variable
round | integer | for **input** variables: steps in which they are manipulable
round | integer | for **output** variables: the 10th power of round for rounding
unit | sign or text | the unit displayed additional to the variable's value (e.g., $)
formula | only **output** variables | the formula how the variable is calculated
icon | string | optional Semantic UI/Font Awesome icon CSS class
