### Styles

- Sponsor color
    - If you want to change the headings on the campaign template (i.e. The Problem, The Solution, Stuff You Need, etc.) ask someone on the creative team to enter the sponsor's hex code into this field.
    - We need to make sure that the color works within our template, so we shouldn't simply promise that any sponsor color will work. Please confer with the creative team for making color promises.
- Alternate background color
    - If you want to change the background color of the Prove It section (or Do It section for SMS Games) ask someone on the creative team to enter the sponsor's hex code into this field.
    - We need to make sure that the color works within our template, so we shouldn't simply promise that any sponsor color will work. Please confer with the creative team for making color promises.
- Alternate text color
    - The creative team will use this field to adjust the copy text of the Prove It section (or Do It section for SMS Games) to make sure that the text is still readable if we end up changing the background color.
- Signup form button label
    - This field changes the copy on the sign up button on the pitch page.
    - This is only to be used in extremely rare cases. One specific use case was when we had members sign up for The Hunt (a grouped campaign) and then asked them to sign up for the individual child campaigns. For this specific case, we changed the copy on those individual child campaigns to "Do It"

### Shipment Form

This form collects addresses from members if we are sending them a physical good. This particular form should *only be used if* we are asking members to fill out another form in addition to an address collection form (i.e. asking for school as well) and we don't want users to provide both pieces of information in the one form (i.e. fill out address *and* school info in one form).

If you would only like to ask members for their address and nothing else, then fill out the Signup Data Form instead.

We built this specifically for Teens for Jeans as were were both offering banners to users and asked them for their school information.

See [Teens for Jeans](https://www.dosomething.org/node/1144/custom-settings) as an example for how to fill out this form.

Also note that if you'd like to access this information, make a request of the data team and let them know that you are looking for information from the Shipment Form.

- Select Shipment Item
    - This is the type of item we are sending our members. This is used for data purposes and is not user facing.
- Shipment Form Link Text
    - This is the copy that will show up in the Stuff You Need sub-section of the Plan It section. It will appear as a hyperlinked bullet point. This bullet will only appear if you have included at least one other bullet in the Stuff You Need sub-section.
    - When a user clicks on this link she will pull up a modal which contains the form.
- Shipment Form Header
    - This is the header for the modal. Keep in mind to keep this short so it does not break into two lines on mobile.
- Shipment Form Copy
    - This copy appears in the modal between the header and the form. Keep this brief and only include information you think is necessary for a user looking to fill out the form.
- Submit Button Label
    - This is the button copy for the form. Keep it simple. "Submit" should suffice.
- Confirmation Message
    - This copy will appear as a purple notification at the top of the screen once the user fills out the form. Acknowledge that we have received the user's request and give an estimate on when she can expect to receive her shipment to arrive.
- Form Submitted Copy
    - After a user fills out the form, the link will persist in the Stuff You Need sub-section. This is the copy a user will see if she clicks on that link after having already filled out the form.
    - Note: you can use copy such as "You submitted this form on [submitted]." and it will pull in the date the user submitted the form (i.e. February 11th).
- Prevent Old People from submitting
    - This will prevent any users 26+ years old from submitting the form. They won't even be presented with the form itself, but instead will see a modal with the Old People Copy you can write in the field below.
    - In general we should not be sending physical goods to old people. We want to save these for our members as much as we can.
- Old People Copy
    - This is the copy that will display in the modal if an old person clicks on the link in Stuff You Need.
    - Explain that these items are only for our members (i.e. Unfortunately Thumb Socks are only available to our members (age 13-25). You can still get involved by visiting the USDOT's initiative http://www.distraction.gov and finding out how to become an advocate for non distracted driving.).

### Goal Settings

- Enable Hot Module
    - If this is enabled, then the hot module will appear provided that you are within the high season date range (found on the /edit view under Timing). If this is disabled, the hot module will not appear, regardless of whether you are within the high season date range or not.
    - Also if this is enabled, then the win module will appear provided that you are within 30 days of the high season end date. If this is disabled, then the win module will not appear, regardless of whether you are within 30 days of the high season end date or not.
- Goal
    - This is the impact goal for the campaign. The impact quantity for any non-flagged reportbacks for the campaign will be summed as progress towards this goal.
- Progress Update
    - This field is meant to be used when we have a verified impact quantity that is more accurate than relying on reportbacks.
    - Examples include Teens for Jeans and Comeback Clothes (where we rely on reporting from the drop off locations) and Thumb Wars or One in Three of Us (where we know how many items were shipped out, which again is more reliable than what is reported back).
    - In the help text the site provides the progress the site has accounted for so from from non-flagged reportbacks. The editor should subtract this number from the number our partner provided, and enter the difference here. I.e. if partner said 1,000 and the total approved quantity is 100, enter 900.
- Mobile Count
    - This is the total number of SMS only signups. This number can be arrived at by summing all subscriptions within the mobile commons campaign except for the web-alpha-opt-in number. We exclude this number because these members are already counted as web signups and so this would be double counting those members.
    - This number is summed with the web signups number and can be used to display number of people doing. We have run an optimizely test with this and are currently awaiting results.
- Hot Module progress override copy
    - Copy here will override the default progress copy in the hot module. Note: The default copy changes as progress increases. Override copy is static. If you create override copy, you’ll need to either delete the copy or change it yourself for this text to update.
    - The copy this overrides are the various "progress copy" values found under the Goals and Hot Module Group of the [Do Something Campaign Config](https://www.dosomething.org/admin/config/dosomething/dosomething_campaign).

![image](https://cloud.githubusercontent.com/assets/6330971/11750552/eae6132e-a001-11e5-85ff-fdc1c82e527d.png)

### Third Party Opt-Ins

These fields are read only on this form. As a campaign lead, you should simply use this field to verify that your campaign is properly connected to MailChimp and Mobile Commons if we want to provide the user with specific experiences via email/SMS.

The majority of our campaigns will not have specific experiences via email/SMS. If that is the case for your campaign, then these fields should be blank.

If your campaign should have these fields populated, ask someone on the communications team to fill them out. S/he can follow the instructions on (link).

### Signup Data Form

This form should be used if we are collecting any additional information from the user (i.e. address or school). 

If you want to collect multiple pieces of information (i.e. address *and* school) and don't want that all to be collecting on one form, then fill out this form for school and the Shipment Form for address (see above).

However if you are just collecting one piece of information, this form should be used.

See [Teens for Jeans](https://www.dosomething.org/node/1144/custom-settings) as an example for how to fill out this form for school.

See [Comeback Clothes] (https://www.dosomething.org/node/362/custom-settings) as an example for how to fill out this form for address.

Also note that if you'd like to access this information, make a request of the data team and let them know that you are looking for information from the Signup Data Form.

- Collect additional signup data
    - Tick this box if you'd like to collect additional information.
- Prompt after signup
    - Tick this box if you'd like to prompt the user with the additional information form immediately after she signs up for the campaign. This form will appear as a modal pop-up as soon as the action page loads.
    - If selected, a user will see this form every time she accesses the action page until she interacts with the form (i.e. fills it out or selects to skip it if that is an option).
- Allow skip
    - Tick this box if you'd like to give the user the option to continue onto the action page without filling out this form.
    - If you prompt the user after signup but don't allow skip then the user will never be able to access the content on the action page without filling out the form.
    - We have used prompt after signup for both Thumb Wars and Teens for Jeans. For Thumb Wars we allowed the user to skip the address collection form (the user can always access it again in Stuff You Need). For Teens for Jeans we did not allow the user to skip the school form. However, the user did have the option to say that she was not participating with her school.
- Prevent Old People from submitting
    - This will prevent any users 26+ years old from submitting the form. They won't even be presented with the form itself, but instead will see a modal with the Old People Copy you can write in the field below.
    - In general we should not be sending physical goods to old people. We want to save these for our members as much as we can.
- Old People Copy
    - This is the copy that will display in the modal if an old person clicks on the link in Stuff You Need.
    - Explain that these items are only for our members (i.e. Unfortunately Thumb Socks are only available to our members (age 13-25). You can still get involved by visiting the USDOT's initiative http://www.distraction.gov and finding out how to become an advocate for non distracted driving.).
- Link Text
    - This is the copy that will show up in the Stuff You Need sub-section of the Plan It section. It will appear as a hyperlinked bullet point. This bullet will only appear if you have included at least one other bullet in the Stuff You Need sub-section.
    - When a user clicks on this link she will pull up a modal which contains the form.
- Form Header
    - This is the header for the modal. Keep in mind to keep this short so it does not break into two lines on mobile.
- Form Copy
    - This copy appears in the modal between the header and the form. Keep this brief and only include information you think is necessary for a user looking to fill out the form.
- Collect User address
    - Tick this box if the additional data you'd like to collect is the user's address.
    - All addresses will be verified through the UPS API. If the address does not match something in the UPS records but is "close" we will suggest a fix to the user. Currently, we are only able to verify US addresses.
- Select Shipment Item
    - This is the type of item we are sending our members. This is used for data purposes and is not user facing.
- Collect User school
    - Tick this box if you would like to ask the user for their school information.
    - School information comes from the Great School Database for K-12 schools and xxx for secondary schools.
- Not Affiliated Label
    - This is the copy associated with a checkbox the user can tick.
    - Suggested copy "I'm not in school."
- Not Affiliated Confirmation Message
    - This copy will appear as a validation message inline on the form if the user ticks the box indicating that she is not affiliated with a school.
    - We put this in to provide a message encouraging users to associate themselves with a school if they are in school. For Teens for Jeans we put "Okay. Only schools that participate are eligible to win $5K and a private school concert from The Vamps!" to show off the sweet incentives schools are eligible for.
- Collect Signup reason
    - Tick this box if you'd like to ask the user an additional question as part of filling out the form (i.e. asking who they will share their Thumb Socks with).
    - Only use this if you actually plan on looking through the requests/responses. This was originally used so that we only provided Thumb Socks to people who actually gave legit answers to who they would share the socks with. If you don't plan on reviewing these answers, then please don't make our users answer the question.
    - Note: if you are collecting this information make sure to let the Data Team know that you would like this information included in your pull.
- Signup Reason Label
    - This is the additional question the user will answer when filling out this form.
- Confirmation Message
    - This copy will appear as a purple notification at the top of the screen once the user fills out the form. Acknowledge that we have received the user's request and give an estimate on when she can expect to receive her shipment to arrive.
- Form Submitted Copy
    - After a user fills out the form, the link will persist in the Stuff You Need sub-section. This is the copy a user will see if she clicks on that link after having already filled out the form.
    - Note: you can use copy such as "You submitted this form on [submitted]." and it will pull in the date the user submitted the form (i.e. February 11th).

### Reportbacks

- Collect number of participants
    - Tick this box if you would like to include the question "How many people did you do this with?" on the reportback form for the campaign.
    - The copy of this question is stored at https://www.dosomething.org/admin/config/dosomething/dosomething_campaign under Standard Campaigns -> Reportback -> Number of Participants Form Label
    - Note: if you'd like to change this copy it will change for *all campaigns* asking this question.

![image](https://cloud.githubusercontent.com/assets/6330971/7712047/d954004c-fe3c-11e4-9888-fe1b0a5ccf60.png)

### Affiliate Configurations
Instructions to implement the opt-out on a campaign [here](https://docs.google.com/document/d/1vs0w5dh5ndtRBxFjTMrwt4ltSQihxnp4JRsv8uITBrU/edit)
