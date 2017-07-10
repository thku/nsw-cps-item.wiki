The basic version of this item cannot collect any data.
If wanted, data collection however should be possible — in theory. Two possible approaches are presented here:

## Asynchronous data transmission
The use of asynchronous data transmission would allow to add a HTML form submission to the `$('#cpsform .ui.button').click()` event in /assets/js/cps-item.js .

## The final data transmission
As data for each variable are stored to generate the visual feedback in the `graphs` variable, these can be used to be sent when the final message is shown and the testing ends.

## Caution: Data transmission requirements
* Data transmission requires the consent of participants!
* Data transmission requires a configured web server and database that is able to store incoming data and to filter malicious input!