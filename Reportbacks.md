# Member Facing

"Reportbacks" only exist for campaigns like Teens for Jeans and Trick or Treat for TP -- campaigns that follow [this template](https://www.dosomething.org/us/campaigns/trick-or-treat-tp). SMS games and experiences, like Don't Drive Intexticated or Less Stress Text -- campaigns that follow [this template](https://cloud.githubusercontent.com/assets/12396076/17085009/59c24182-519b-11e6-977e-581e845056d5.png) -- do not have reportbacks. Therefore, this documentation only covers campaigns of the former variety.

Currently, members can only submit one repotback per run of a campaign. However, they can update their reportback any number of times before the campaign closes -- meaning that they can submit any number of photos and update their impact quantity  (ex. jeans collected, cards made, etc.) through the end of the campaign. There is currently no way for members to delete photos they've uploaded to the site.

After submitting one photo, members are unable to change their impact quantity or quote without adding a new photo. This is to prevent updates to the impact quantity that are not backed up by a photo proving the additional impact.

## Submitting Over the Web
Members submit reportbacks (photos proving they took the campaign's action) in the PROVE IT section of the campaign. Only members who have signed up for a campaign can report back on it. Photos cannot be smaller than 480 by 480 pixels, and all photos submitted are required to have a caption under 60 characters. 

After members submit a reportback, they are brought to the alpha permalink page, which looks like this.

https://thor.dosomething.org/reportback/80601
![](https://cloud.githubusercontent.com/assets/12396076/17084924/a3ff1066-5198-11e6-873c-bee00031330a.png)

From here, members have the option to share their photo via Facebook, Twitter, or Tumblr. 

![](https://cloud.githubusercontent.com/assets/12396076/17084930/d8c25cea-5198-11e6-8965-ecd7bd07aa8a.png)

If someone (a beta) clicks on the link that was shared on social media, they are brought to the beta permalink page, which highlights the alpha's reportback photo and caption, and invites the beta to sign up for the campaign by highlighting the campaign's problem and solution. The title of the permalink will change to pull in the alpha's first name and invite the beta to join DoSomething.org. If the campaign has closed, the button will say "EXPLORE CAMPAIGNS" and will bring members to the Explore Campaigns Page.

![](https://cloud.githubusercontent.com/assets/12396076/17084906/0329b57e-5198-11e6-9583-7fb4cffe607a.png)

Like most instances of copy that appear on template pages, copy like "You rocked this campaign!" can be edited in the [Drupal configuration](https://thor.dosomething.org/admin/config/dosomething/dosomething_campaign). Please note that if any similar fields are updated in the Drupal config, the new copy needs to be translated, POEditor needs to be refreshed with prod content, and the translated content needs to be added so that the Brazilian Portuguese and Mexican Spanish experiences are not "infiltrated" by English content.

## Submitting Over SMS

* web vs. mobile accounts
* only staff picks
* can just text in the rerptback keyowrkd
* fake email address
* 



# Reviewing

The process of reviewing reportbacks is detailed [here](https://github.com/DoSomething/phoenix/wiki/Campaigns-Guide).

A few notes on the reviewing proces:
* While reportbacks are stored on the campaign run in the database, they are only accessible in the Drupal UI via the campaign node by clicking the [reportbacks tab](https://thor.dosomething.org/us/node/3271/rb) (viewable when logged in as an admin). Navigating to the [reportbacks tab](https://thor.dosomething.org/us/node/6151/rb) on the campaign run node will not allow you to see reviewed and pending reportbacks.
* Reportbacks arrive in the inbox when a new photo is uploaded to the site and submitted. Photos in the inbox are ordered by oldest first and are shown 25 at a time. There is no way to skip to newer reportbacks without reviewing older ones first. In the case that there is an overwhelming number of reportbacks to review (woo!), [a script](https://github.com/DoSomething/phoenix/issues/6392) has been created to batch exclude reportbacks below a certain impact quantity to clear the inbox. After the impact quantity threshold has been decided and approved by the appropriate campaign lead, the script can be run by a dev. 
* All 25 reportbacks must be reviewed before the reviewer can submit their choices (ex. approved, promoted, excluded, flagged). If a reviewer is trying to submit their review choices and is getting a Drupal error not allowing them to submit, it is likely because some photos were not assigned a review choice.
* Only one person can review reportbacks for a campaign at a time. Multiple people reviewing will cause errors.
* Reportback submitting and reviewing code is both complicated and of critical importance to our KPIs, and should only be updated with rigorous QA when absolutely necessary.

# Data Structure

Currently, members can only submit one repotback per run of a campaign. However, they can update their repotback any number of times before the campaign closes. This results in a data structure as follows:

* UID 
* Run NID
* RBID
* FID
* 




