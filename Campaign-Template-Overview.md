Our campaigns are the many ways our young people can take action. They vary across cause, type of action, and amount of time required to take the action. We have over 200 campaigns on site.

The campaigns template is a consistently structured way to store and display all of this content. There are two types of campaigns that use the campaign template: regular campaigns (ex. Teens for Jeans) and SMS games (ex. Pregnancy Text).

For our members our regular campaigns have two main states:

- pitch page (user sees this page if she is not signed up for the campaign; includes info to convince user to sign up for the campaign)
- action page (user sees this page once she is signed up for the campaign; it includes all the necessary information for completing the action, including a form for the user to report back on her action)

To help determine if you should create a campaign, iterate on a campaign, close a campaign, or archive a campaign, please refer to this [new campaign node ruleset](https://docs.google.com/a/dosomething.org/document/d/1MgRyabN7rV1ARMPfdHcY1MZY4B-MH1FD0vVqv8e59dE/edit?usp=sharing).

In order to create a campaign, go to https://www.dosomething.org/node/add/campaign or hover over and click content->add content->campaign on the admin tool bar.

![image](https://cloud.githubusercontent.com/assets/6330971/7705948/79cbd144-fe15-11e4-9b32-11317d145e8f.png)

The campaigns template has the following tabs for admins. If you don't see one of the following tabs fear not, it's most likely because it either a. doesn't apply to that campaign (i.e. Closed, Active, and/or Archive Activity) or b. your user role doesn't have access to those tabs. If you don't see the tab you need, please ask one of the friendly folks on the product team and they'll be happy to assist you.

![](https://cloud.githubusercontent.com/assets/12396076/11749936/94471a0c-9ffe-11e5-9997-c4b6a882f65a.png)

### View

* View is what a member will see when they are signed up for the campaign and logged in. If the campaign is in the closed state, the view tab will show the closed view of the campaign. Obviously if the campaign is unpublished, members will be taken to a 404 page.

### Edit

* Edit is the form site editors fill out to create a campaign. Nearly all of the changes you'd like to make to a campaign can be made from this form.
* [Documentation on the Edit Tab](https://github.com/DoSomething/product/wiki/Campaign-Template:-Edit-Tab)

### Translate

* The translate tab is the source of truth for which translations of a campaign exist and are published.
* Documentation on the Translate Tab

### Revisions

* This tab stores all previous revisions that have been made to a campaign. Here you can track who made a change when and also compare from one revision to another.

### Custom Settings
* This tab includes more unique customizations you can make to a campaign including:
    * Different styles for sponsors
    * Additional signup data like address collection form for shipping out items or school collection
    * Impact and signup goals and progress
    * A view of MailChimp and Mobile Commons groups connected to the campaign
    * Asking for # of participants on the reportback form
* [Documentation on the Custom Settings Tab](https://github.com/DoSomething/product/wiki/Campaign-Template:-Custom-Settings)

### Pitch

* This tab shows what the page looks like to users who are not signed up for the campaign. This view is called the "pitch" page, as it pitches the campaign to the user in the hopes that they will sign up.

### Closed

* This tab shows what the campaign will look like once you put the campaign in the closed state.
* See documentation on closing campaigns (link)
* Note: partners can see this tab by sending them directly to the link (i.e. https://www.dosomething.org/node/362/closed) if they are signed in using the partnership username.

### Active

* This tab shows what the action page will look like once you put the campaign into the active state.
* Note: partners can see this tab by sending them directly to the link (i.e. https://www.dosomething.org/node/362/active) if they are signed in using the partnership username.

### Remove Signup

* This tab allows editors to remove their signup from the campaign. This is especially useful for testing purposes when we ask for additional information like address or school.

### Signups

* This tab shows all users who have signed up for a campaign and the timestamp of their signup. Please note that timestamps appear in the timezone set in your user profile.

### Archive Activity

* This tab should be used when running a campaign for a second (third, etc.) time. It moves all signups and reportbacks for this campaign over to a campaign run associated with the campaign. This way a user is able to start fresh on a campaign instead of updating her reportback record from a previous year and campaign leads are able to more accurately determine sign up and reportback numbers for the new run. 
* Documentation of Campaign Runs and Archiving Activity Link

### Reportbacks

* This tab shows all reportbacks for the campaign. All reportbacks are either in the inbox or reviewed tab.
* The inbox displays unreviewed reportbacks, starting with the oldest first. If there are more than 25 reportbacks, they are displayed over multiple pages.
* The reviewed tab allows editors to sort by different status to view which reportbacks are approved, promoted, etc.
* Documentation on Reviewing Reportbacks

### Editing the Gradient of the Hero Image
* You'll need to do this in Optimizely
* Create an experiment
* Click "Options"
* Select "Experiment CSS"
* Here's the CSS you will use

.header.-hero:before { background: none }

However, this isn't great for the white font in the Title and CTA. Here's CSS for a semi-gradient:

.header.-hero:before { background: linear-gradient(transparent 40%, rgba(0, 0, 0, .1) 70%, rgba(0, 0, 0, .4) 97%, rgba(0, 0, 0, .65)) }
