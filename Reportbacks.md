# Reportback Submission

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

For campaigns with SMS flows (typically sponsored and staff pick campaigns), members can submit reportbacks over SMS. These reportbacks are sent to the same place as reportbacks submitted over web, and are reviewed in the exact same manner. A few notes:

* Only a small number of campaigns will ever have reportbacks that come in via SMS, as the majority of the campaigns in the database have never been a staff pick or sponsored. Additionally, not all staff picks have SMS flows. Check with the mobile team or campaign lead to find out if a campaign has an SMS flow.
* For each campaign with an SMS flow, there is a keyword that is used to start the reportback submission flow. This means that a member not signed up for the campaign can submit a reportback for the campaign. This is a rare occurrence, but can happen (James?).
* Because of the way the system is set up, some members have two unconnected accounts -- one on web with their email address, and one on mobile with their phone number. Additionally, some members have only given us their phone number, or only given use their email address, and therefore only exist on one platform. Lastly, some members provided us their emails and phone numbers at the same time, and have one account with both their email address and phone number. For members with two unconnected accounts, reportbacks they submit over mobile will never be associated with their web account. Competition leads should be cautioned against suggesting members text in the reportback keyword to reportback unless the member's phone number and email address are associated with the same account. In the case that a member in a competition with two unconnected accounts reported back via mobile, their reportback would not appear in the leaderboard.
* For a reportback to appear in the inbox, the reportback must be associated with a UID and email address. If a reportback is submitted by a member who has only given us their phone number and has never reported back, we will create a UID for them in Drupal, and assign a fake email address in this format: [theirphonenumber]@mobile (ex. 8609890489@mobile).

# Reviewing

The process of reviewing reportbacks is detailed [here](https://github.com/DoSomething/phoenix/wiki/Reportback-Reviewing).

A few notes on the reviewing process:
* Reportbacks are collections of photos, an impact quantity, a quote submitted by a member. Photos have their own file IDs (FIDs) that are tied to a reportback (RBID). The _files_ are what are marked as approved, promoted, excluded, and flagged, and these choices ladder up to a status on the reportback itself (a NULL, 0, or 1). The status of the RBID determines if the quantity tied to the reportback is counted in the total impact count of a campaign run (reportbacks with any file marked as flagged are given a status of 1 and are not counted in the impact quantity). The status of the files determines if the photos are shown in the campaign gallery in the PROVE IT section (for example, excluded and flagged files are not shown in the gallery).
* While reportbacks and their files are stored on the campaign run in the database, they are only accessible in the Drupal UI via the campaign node by clicking the [reportbacks tab](https://thor.dosomething.org/us/node/3271/rb) (viewable when logged in as an admin). Navigating to the [reportbacks tab](https://thor.dosomething.org/us/node/6151/rb) on the campaign run node will not allow you to see reviewed and pending reportbacks.
* Reportback files arrive in the inbox when a new photo is uploaded to the site and submitted. Photos in the inbox are ordered by oldest first and are shown 25 at a time. There is no way to skip to newer reportbacks without reviewing older ones first. In the case that there is an overwhelming number of reportbacks to review (woo!), [a script](https://github.com/DoSomething/phoenix/issues/6392) has been created to batch exclude reportbacks below a certain impact quantity to clear the inbox. After the impact quantity threshold has been decided and approved by the appropriate campaign lead, the script can be run by a dev. 
* All 25 reportback files must be reviewed before the reviewer can submit their choices (ex. approved, promoted, excluded, flagged). If a reviewer is trying to submit their review choices and is getting a Drupal error not allowing them to submit, it is likely because some photos were not assigned a review choice.
* Only one person can review reportback files for a campaign at a time. Multiple people reviewing will cause errors.
* Reportback submitting and reviewing code is both complicated and of critical importance to our KPIs. Any changes should be rigorously tested.

# Manually Adding Reportbacks

Sometimes, members will be unable to submit a reportback or miss the submission deadline for a reason out of their control. In these scenarios, they might ask the campaign lead to submit the reportback for them. 

Once the campaign/competition lead has received all the information that the site requires for reportback submission, they can manually input it into [this form](https://www.dosomething.org/admin/users/rb/add) on the member's behalf. The help text on the form should be followed _exactly_ for the form to work correctly. Sometimes multiple upload attempts are required for the photo to submit.

# Manually Editing Reportback Quantity

Scenario: 
The member submitted a great photo and caption, but the quantity is off. 

To Fix:
* While an admin is reviewing the reportbacks, they should right click the submitted time on the far left of the screen, and open the reportback in a new tab.
* They should mark the file as approved/promoted/excluded.
* The should save all RB review choices.
* Immediately after, they can edit the RB quantity by going to https://www.dosomething.org/reportback/RBID/edit (removing the "admin" and adding "/edit") to the URL they opened in a new tab.
* There, they can scroll down to the quantity, change to the correct quantity, click "update submission"

# Data Structure

Currently, members can only submit one reportback per run of a campaign. However, they can update their reporback any number of times before the campaign closes. This results in a data structure as follows, across two tables in our database:

`dosomething_reportback`

![](https://cloud.githubusercontent.com/assets/12396076/17102542/145bfbee-5248-11e6-9438-3c8f205ca246.png)

* RBID -- the reportback ID. Members can only have one per campaign run.
* UID -- the user ID for the member, as referenced in Drupal.
* NID -- the node ID of the campaign that the member is reporting back on
* Run NID -- the campaign run NID that the reportback is associated with
* Created -- the UNIX timestamp for the time the reportback was created at by the member
* Updated -- the UNIX timestamp for the time the reportback was updated at by the member (Aaron?)
* Quantity -- the amount of "nouns verbed" by the member (ex. jeans collected, cards made). There is only one quantity associated with each RBID, and it can be updated any number of times while the campaign is still open.
* Why_Participated -- the member's answer to the question, "Why is this campaign important to you?" There is only one quote associated with each RBID, and it can be updated any number of times while the campaign is still open.
* Num_Participants -- a field sometimes turned on for the reportback section of campaigns, asking members how many people they participated in the campaign with. It's not used often because it's not necessarily a meaningful number (ex. if you ran a jean drive at your school, did you participate in the campaign with the ten members of your club that organized the drive with you, or the 250 people in your school who donated jeans?)
* Flagged -- this contents of this field is either a NULL, 0, or 1. If it's NULL, it means the reportback has not been reviewed yet. If it's 0, it means that no FIDs associated with the reportback have been reviewed as `flagged`. If it's 1, it means that at least one FID associated with the reportback has been reviewed as `flagged`. A status of 1 removes the corresponding quantity from the impact total for the run. 
* Flagged_Reason -- when a reviewer flags a file, they can note why they flagged the file (ex. irrelevant, inappropriate, etc.). That reason is noted here.
* Promoted -- Aaron? 
* Promoted_Reason -- Aaron?

`dosomething_reportback_file`

![](https://cloud.githubusercontent.com/assets/12396076/17102497/dbcb8484-5247-11e6-8cdf-33b7338e7283.png)

* RBID -- the reportback ID. Members can only have one per campaign run.
* FID -- the user ID for the member, as referenced in Drupal.
* Caption -- the up to 60 character caption for the member submitted photo  
* Status -- the review choice assigned to the file by an admin (ex. approved, promoted, excluded, flagged, pending)
* Reviewed -- the UNIX timestamp when the file was assigned a choice (approved, promoted, excluded, flagged)
* Reviewer -- this is the UID of the admin that reviewed the file. For this reason, admin accounts should never be shared between staff members or staff members and interns.
* Review_Source -- this shows where the reportback was reviewed. Examples include the[taxonomy page](https://www.dosomething.org/taxonomy/term/16/rb) or the inbox on the campaign page itself.
* Source -- this is the origination source of the reportback. Currently, only reportbacks that come through the mobile app are tagged (ex. `mobileapp_ios` and `mobileapp_android`)

If any file (photo) associated with a RBID is marked as flagged, the entire RBID will receive a flagged status of 1, and the impact quantity associated with that RBID will not be counted towards the impact total for that run. 



