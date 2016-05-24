##Editor's Note

The Hot Module and Win Module have been killed because they did not effectively increase report back rate or shares. For a full debrief review the [Failfest presentation](https://docs.google.com/presentation/d/13CeQY9-g0Vm7-S0UNrj_klDK_5WVma5401hAb0s0mw0/edit#slide=id.g1df791dcc_238).

## Calculating the Goal

Goals are calculated using the [Impact Calculator](https://docs.google.com/spreadsheets/d/1f8R4kb9GNM1jnSqZyazO9tDEJE-5hwQstTHOX3SaNC8/edit#gid=201543328) and the [Hot Module Goals](https://docs.google.com/spreadsheets/d/1QB9osXRqwp19dEIhqg0z0wIVrvZ4wlsCYzeZcCaRtdQ/edit#gid=40) tab of the Staff Pick + Event Calendar spreadsheet. If your campaign has reportbacks, make sure all reportbacks have been reviewed for the campaign before calculating the goal.

* Start by filling out the columns in the [Hot Module Goals](https://docs.google.com/spreadsheets/d/1QB9osXRqwp19dEIhqg0z0wIVrvZ4wlsCYzeZcCaRtdQ/edit#gid=40) tab of the Staff Pick + Event Calendar spreadsheet, using this key and in the following order:

* **Column A:** Campaign Name. Self explanatory.
* **Column B:** This is the node ID for the campaign. The node ID is the number between /node/ and /edit/ in the campaign URL when you are looking at a campaign's edit tab.
* **Column C:** This is the total amount of impact approved thus far. If you have reviewed reportbacks for this campaign less than an hour ago, wait an hour before checking the total impact under Custom Settings >> Goal Settings >> total approved quantity.
* **Column E:** Put the name of the campaign QB.
* **Column H:** Put in the reportback rate for the campaign. 3% is fair for most campaigns.
* **Column I:** This is the average number of items/reportback. (On average, how many jeans will members report back? How many flyers will they post? How many grandparents will they wire?) This can be calculated by using the following SQL query, pulling the results into a CSV, removing all flagged reportbacks and duplicates, and finding the average of the impact. If the average seems high, feel free to recalculate the impact without the largest 5-10 reportbacks. If the campaign is new, use your best conservative guess as the campaign lead.
* **Column J:** Is the campaign getting an SMS broadcast? Is it targeted (ex. people who responded to the Charleston broadcast), biweekly, or monthly?
* **Column K:** Ask the Digital Media Associate to fill in how many Facebook posts they can allocate toward the campaign while it is hot.
* **Column L:** Put in what kind of (if any) WeeklyDo email support the campaign will get.
* Column M: Does the campaign have a scholarship? Fill in this space with Yes or No.
* **Column N:** Fill this data into the [Impact Calculator](https://docs.google.com/spreadsheets/d/1f8R4kb9GNM1jnSqZyazO9tDEJE-5hwQstTHOX3SaNC8/edit#gid=201543328). Calculate days running based on the duration of the campaign. "Confidence" can be any decimal between .01 and 1 -- a confidence of 1 means you are confident in the calculation of a goal based on the inputs. If this is a new campaign or one that seems difficult, feel free to reduce your confidence in the calculation (maybe between 60 and 90%) to allow for some wiggle room. Write the calculated goal into column N, and note the degree of confidence you used for your calculation.
* **Column G:** Add the number in column N to the number in column C and round up or down to nearest ten. (ex. It would be really weird to have a goal of 287 flyers posted, and 290 is very close to 300, so I would just say 300 as the goal.)

## Setting Up the Hot Module

Take these steps to ensure the hot module is set up correctly:

* **Ensure the correct campaign lead is listed as the author of the campaign and has a photo associated with their profile.** 
A campaign's author can be found by scrolling to the bottom of a campaign's edit tab, clicking on the "Authoring Information" tab, and looking at the "Authored By" field. By default, the lead that created the campaign is listed as the author. If this person is not running the campaign, slowly type in the UID of the correct lead, and choose the correct UID from the dropdown menu. Check that the author has a photo associated with their profile by going to the "Edit Info" tab of their user profile. If there isn't a photo, ask the Creative Team to upload one (before the campaign is hot!)
* **Set the high season start and end dates for the duration of the campaign. Ensure the years are correct.**
* **Under Custom Settings >> Goals Settings >> Check the "Enable Hot Module" checkbox.**
* **Under Custom Settings >> Goals Settings >> Goal, enter the calculated goal.** 
Note that reportback quantities approved after the campaign goes hot will build on the total approved quantity thus far. The "total approved quantity" is calculated by adding the impact quantities of the approved, promoted, and excluded reportbacks. Unreviewed reportbacks and flagged reportback quantities are not included in this number. If the total reviewed quantity should be reset to zero, activity for the campaign needs to archived (LINK).

![](https://cloud.githubusercontent.com/assets/12396076/11754739/481d2ffa-a01b-11e5-8170-ab607ec3ce60.png)

## Turning on the Hot Module

The hot module will turn on if:

* The current date is between the high season start and end date set on the campaign's edit tab.
* The "Enable hot module" checkbox under Custom Settings >> Goals Settings is checked. At any time, the hot or win module can be turned off by unchecking this box.

![](https://cloud.githubusercontent.com/assets/12396076/11754277/2da7fb3a-a018-11e5-8eb6-712476414647.png)

## Maintaining the Hot Module

* Review reportbacks for the campaign every couple of days. Based on when reportbacks are approved, impact is added to the graph. Therefore, more consistent reviewing will show a steadier graph and an ever increasing impact. Reviewing reportbacks is especially important near the beginning of a campaign, when the aggregated impact is far from the goal.
* For a campaign where impact is also aggregated by a third party (like Comeback Clothes), you can update the impact progress displayed in the hot module with this information. Simply subtract the total approved impact from the impact our partner provided, and enter the difference into the "Progress Update" field. (i.e. if partner said 1,000 and the total approved quantity is 100, enter 900 into the field.) Member reported impact will build on the number input into the "Progress Update" field.
* The copy in the speech bubble above a campaign lead is coded into the site and changes to encourage different behavior depending on how far we are from the goal. Different messages appear at 0-20%, 21-40%, 41%-60%, 61%-80%, 81%-99%, and 100% and above. However, leads can change the content in the speech bubble by entering their desired copy in the "Hot Module Progress Override copy" field. However, this copy needs to be manually changed as impact increases -- the coded copy will not appear if this field is filled out. To revert back to the updating coded copy, erase all content from this field.

![](https://cloud.githubusercontent.com/assets/12396076/11755087/e3ed7cbc-a01d-11e5-8b33-369f2e93ccda.png)

## The Win Module

The win module is scheduled to appear for the 30 days after a campaign's hot season end date. It will display the total impact achieved during the campaign's hot season, encourage visitors to the page to add their impact in the Prove It section, as well as share the amount of impact created on their Facebook, Twitter, and Tumblr.