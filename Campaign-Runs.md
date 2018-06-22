# Definition

Campaign runs:

a) store campaign sign up and reportback activity during a set amount of time  
b) determine whether the associated campaign is in its active or closed state  
c) store and display the closed state content for a campaign  
d) group signup and reportback activity for a campaign, providing the basis for all campaign related data 

# The Purpose

Campaigns are closed and re-opened at different times for different reasons. Sometimes, a campaign was a timeblocked staff pick (had a sponsor, scholarship, influencer, was a spotlight campaign ) OR maybe there was a cause win that means that the campaign is no longer relevant!
- For example, [Beat the Microbead](https://www.dosomething.org/us/campaigns/beat-microbead) saw related legislation pass in the US, but microbeads are still is a problem in the rest of the world, so we could theoretically keep that open for global members to fight the good fight.
- [Dunk You Very Much](https://www.dosomething.org/us/campaigns/dunk-you-very-much) was a campaign deemed relevant to both GL EN and US EN audiences. When it ran in the spring of 2015, it was open for both GL EN and US EN audiences, and had a scholarship available for US EN users, but not for GL EN users. After the scholarship closed in the US, we wanted to close the campaign in the US, but wanted to keep it open for GL EN users (because we don’t run scholarships outside the US, there is no reason to close the campaign for GL EN members). Additionally, we have limited campaigns available on "outside the US” experiences (GL EN, MX SP, and BR PG), so we want to keep as many campaigns as possible open for those users.

For these different scenarios, we want to group activity in a meaningful way. For example, when a campaign has a scholarship attached, the volume of sign ups and rate of reporting back will be higher than if there wasn't a scholarship attached, because organizational efforts are being applied to drive success before a deadline. Without distinguishing that timeblock from the time the campaign was merely in the database, it would be harder to parse meaning from stats like "average days to reportback" or "conversion rate" or "reportback rate."

# Creating a Run

*Important Note: Campaigns cannot be published without a run being set.

To set up a run on a new campaign, you first need to [create a campaign](https://github.com/DoSomething/product/wiki/Campaign-Template-Overview). Then, create a new run in the Drupal configuration by going to Content > Add Content > Campaign Run while logged in as an admin.

**If you are adding a run to an existing campaign**, you *must* close the previous run. You can do this by going to the campaign edit page in Drupal, clicking the campaign run, and setting a close date. Read the instructions around choosing a date!

![](https://user-images.githubusercontent.com/2658867/41780410-a61a5096-7602-11e8-92fa-746220d43427.png)
![](https://user-images.githubusercontent.com/2658867/41780424-b0c2930a-7602-11e8-898d-049e3726fac2.png)

### Basic Info
Fill out the description and title fields, and then type the campaign name in the "campaign" field slowly. A list of campaigns that match what you've entered thus far will appear and you can then choose the correct campaign in the dropdown menu.

### Timing

These dates determine whether the campaign is open or closed, and group sign up and reportback activity. If the run has no end date selected, the campaign will stay active until the end of time, If the campaign run does have an end date, the campaign will automatically switch to the closed state at 12:05 AM ET the day after the end date. The dates set here are different than the dates set on the campaign node. 

To select an end date, click "Show End Date" and use the dropdown menu to select a date. Be sure the date is correct, and not simply the date that autofills in the field. If the campaign is translated and open across different translations, then the start and end dates must be correctly set for every translation of the run. 

![](https://user-images.githubusercontent.com/2658867/41780424-b0c2930a-7602-11e8-898d-049e3726fac2.png)

### What You Did, The Buzz, and Winners
_This is only for campaigns that are on Ashes._
When the current date is after the campaign run's end date, this content appears in the campaign closed state ([example](https://www.dosomething.org/us/campaigns/bake-sales-babies)). These fields are filled out by the campaign lead. Regardless if they are filled out or not, however, the campaign will close 5 minutes after the set end date.

# Setting a Run on a Campaign in Ashes

Once a run is created:
1. Head to the campaign node and the "Current Run" field under "Basic Info." 
2. If there is a run already associated with it, you **must* double check that a close date has already been applied. Check this by clicking the campaign run link there and seeing if there's an end date.
![](https://user-images.githubusercontent.com/2658867/41780410-a61a5096-7602-11e8-92fa-746220d43427.png)
![](https://user-images.githubusercontent.com/2658867/41780424-b0c2930a-7602-11e8-898d-049e3726fac2.png)
3. The run you created and associated with the campaign should appear in that field's dropdown menu.
4. Pick that
5. Save the page

# When You Should Set a New Run

Create and set a new run for a campaign when: 

* You do not want members to be able to add to their previous impact total (because now there is a competition running or because it may give someone an unfair chance in a scholarship drawing).
* You want to be able to separate future signups and/or reportbacks from previous sign ups, and don’t have a reason to create a new campaign (ex. you’re adding a scholarship opportunity).
* Signup and reportback activity is going to be behave dramatically differently than it has in the past.
* You are re-opening a campaign

If a campaign is going to be active in more than one translation, think very critically about whether the activity should be grouped across translations. Here's a couple of ways to think about it:
* Thumb Wars is running without a sponsor, and it is decided that the campaign that can run in both US EN and GL EN, both on run 3. In the US, the campaign has a scholarship for the entirety of March and April. At the end of April, we close the campaign in the US, but want to keep the GL EN translation open. Because we don't want the sign up and reportback numbers to continue increasing while the campaign is open for GL EN members, we should end run 3 for both US EN and GL EN users, create a run 4 in GL EN, and associate it with the GL EN translation of the campaign node.
* Beat the Microbead is a campaign that was created in both US EN and GL EN, with both translations set to run 1. On the very last day of June 2016 (I'm making this up) we saw related legislation pass in the US, meaning that members don't need to do the campaign anymore. However, microbeads are still is a problem in the rest of the world, so we would want keep that open for global members to fight the good fight. In this case, we should close run 1 of both the US EN and GL EN translations, create a run 2 in GL EN with no end date, and change the "Current Run" field on the GL EN translation of the campaign to run 2. The US EN translation should continue to be associated with run 1 in the "Current Run" field.

# Archived Below
**Translating a Run**

If a campaign is going to be active across multiple translations, you'll need to translate the run (by going to the run node, clicking the translate tab, and clicking add in the column titled "Operations" in the appropriate translation row). Once you've added a translation, check to see that the description, title, campaign, and timing fields are set correctly, and save. Return to the associated campaign node, go to the translation of the campaign you need to set a run for, and set the run under the "Current Run" field.

Please note that associated runs will _not_ appear in the dropdown menu for translations unless the _run node_ is translated correctly.

**Runs + Mobile Commons**

Some campaigns (SMS Component and SMS-Only, see definitions [here](https://github.com/DoSomething/quasar/wiki/Glossary)) have activity that exists in both Drupal and Mobile Commons. To identify which Mobile Commons campaign is associated with which campaign in Drupal, we use the description field on Mobile Commons, here:

https://cloud.githubusercontent.com/assets/12396076/17147783/3c965f74-5332-11e6-86f5-c30280c74190.png

Filling out the description field on a Mobile Commons campaign:
1) correlates the Drupal and Mobile Commons campaign(s) with each other
2) attributes SMS activity to the correct campaign run so that sign up numbers take into account both web and mobile activity

We use a comma and space as a delimiter* to separate the campaign NID from the campaign run ID in the "description" field of a Mobile Commons campaign.

A delimiter is a sequence of one or more characters used to specify the boundary between separate, independent regions in plain text or other data streams. An example of a delimiter is the comma character, which acts as a field delimiter in a sequence of comma-separated values. 
