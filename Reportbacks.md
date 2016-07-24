# Member Facing

Currently, members can only submit one repotback per run of a campaign. However, they can update their reportback any number of times before the campaign closes -- meaning that they can submit any number of photos and update their impact quantity  (ex. jeans collected, cards made, etc.) through the end of the campaign. There is currently no way for members to delete photos they've uploaded to the site.

After submitting one photo, members are unable to change their impact quantity or quote without adding a new photo. This is to prevent updates to the impact quantity that are not backed up by a photo proving the additional impact.

## Submitting Over the Web
Members submit reportbacks (photos proving they took the campaign's action) in the PROVE IT section of the campaign. Only members who have signed up for a campaign can report back on it. Photos cannot be smaller than 480 by 480 pixels, and all photos submitted are required to have a caption under 60 characters. 

After members submit a reportback, they are brought to the alpha permalink page, which looks like this.



From here, they have the option t o


## Submitting Over SMS


# Reviewing

The process of reviewing reportbacks is detailed [here](https://github.com/DoSomething/phoenix/wiki/Campaigns-Guide).

A few notes on the reviewing proces:
* While reportbacks are stored on the campaign run in the database, they are only accessible in the Drupal UI via the campaign node by clicking the [reportbacks tab](https://thor.dosomething.org/us/node/3271/rb) (viewable when logged in as an admin). Navigating to the [reportbacks tab](https://thor.dosomething.org/us/node/6151/rb) on the campaign run node will not allow you to see reviewed and pending reportbacks.
* Reportbacks arrive in the inbox when a new photo is uploaded to the site and submitted. Photos in the inbox are ordered by oldest first and are shown 25 at a time.
* All 25 reportbacks must be reviewed before the reviewer can submit their choices (ex. approved, promoted, excluded, flagged). If a reviewer is trying to submit their review choices and is getting a Drupal error not allowing them to submit, it is likely because some photos were not assigned a review choice.
* Only one person can review reportbacks for a campaign at a time. Multiple people reviewing will cause errors.
* Reportbacks


# Data Structure

Currently, members can only submit one repotback per run of a campaign. However, they can update their repotback any number of times before the campaign closes. This results in a data structure as follows:

* UID 
* Run NID
* RBID
* FID
* 




