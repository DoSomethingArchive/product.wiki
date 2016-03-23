#### What Does the Campaign Response Map to in the App?

- `data[:index].cover_image.default.sizes.landscape.uri`: Campaign image
- `data[:index].title`: Main title for campaign _(ex: Music March Out)_
- `data[:index].tagline`: Call to action tagline _(ex: Run a musical walk out...)_
- `data[:index].solutions.copy.raw`: Solution statement 1 _(ex: Showing your school board that...)_
- `data[:index].solutions.support_copy.raw`: Solution statement 2 _(ex: Fight for music by taking up...)_
- "When you're done, submit your photo...": This copy is static and used for every campaign. Not taken from web anywhere.

###### [Upload Reportback](https://github.com/DoSomething/product/blob/master/LetsDoThis/Screens/Reportback/Upload%20Reportback*.png)
- `data[:index].reportback_info.noun`: reportback noun
- `data[:index].reportback_info.verb`: reportback verb
- The two above combine to describe what action the user has taken. "Number of :noun :verb" _(ex: Number of protesters attended.)_


Photos should infinite scroll. Android accomplishes this by querying for photos 20 at a time and when the scroll nears the end of the list of photos, it'll query for 20 more.

## Push Notifications

For push notifications, we'll be using [Parse](https://parse.com/).

#### Register for Push Notifications

1. Initialize Parse on the app
2. Get the Parse installation ID
3. Submit the Parse installation ID to the [PUT /users/:user_id](https://github.com/DoSomething/northstar/wiki/Spec#updating-a-user) endpoint, including the installation ID in the request body under `parse_installation_ids`.


## Google Analytics

#### Tracking ID

See [here](https://github.com/DoSomething/ServerConfig/wiki/3.0-Mobile-app:-Let's-Do-This#google-analytics).

#### Screen Names

For tracking screen views, use the names below.

##### Main Feed - by Interest Group

- `taxonomy-term/:id` [\[ref\]](https://github.com/DoSomething/product/blob/master/LetsDoThis/Screens/Discovery/Main%20Feed.png)

##### Campaign detail - by different states

- `campaign/:id/completed` [[ref](https://github.com/DoSomething/product/blob/master/LetsDoThis/Screens/Discovery/Campaign%20Post-Reportback.png)]: View for a campaign the user has already submitted a reportback for
- `campaign/:id/proveit` [[ref](https://github.com/DoSomething/product/blob/master/LetsDoThis/Screens/Discovery/Campaign%20Detail.png)]: View for a campaign the user has signed up for, but not reported back on
- `campaign/:id/pitch` [\[ref\]](https://github.com/DoSomething/product/blob/master/LetsDoThis/Screens/Discovery/Campaign%20Presignup.png): View for a campaign the user has NOT yet signed up for
- `campaign/:id/reportbackform` [[ref](https://github.com/DoSomething/product/blob/master/LetsDoThis/Screens/Reportback/Upload%20Reportback*.png)]: View for a campaign's reportback form screen in the reportback process

##### Reportback

- `reportback-item/:id` [[ref](https://github.com/DoSomething/product/blob/master/LetsDoThis/Screens/Discovery/Solo%20Reportback.png)]

##### Hub

- `user-profile/self` [[ref](https://github.com/DoSomething/product/blob/master/LetsDoThis/Screens/Hub/Hub*.png)]: User is viewing their own Hub screen
- `user-profile/:id` [[ref](https://github.com/DoSomething/product/blob/master/LetsDoThis/Screens/Hub/Public%20Hub*.png)]: User is viewing the Hub of a different user
- `settings` [[ref](https://github.com/DoSomething/product/blob/master/LetsDoThis/Screens/Settings/Settings.png)]: Settings screen

##### Onboarding / Login

- `onboarding-first` [[ref](https://github.com/DoSomething/product/blob/master/LetsDoThis/Screens/Onboarding/Actions*.png)]
- `onboarding-second` [[ref](https://github.com/DoSomething/product/blob/master/LetsDoThis/Screens/Onboarding/Invites*.png)]
- `user-connect` [[ref]()]
- `user-login` [[ref](https://github.com/DoSomething/product/blob/master/LetsDoThis/Screens/Onboarding/DS%20Sign%20In*.png)]
- `user-register` [[ref](https://github.com/DoSomething/product/blob/master/LetsDoThis/Screens/Onboarding/Account%20Creation*.png)]

##### Error
- `epic-fail` [[ref](https://github.com/DoSomething/product/blob/master/LetsDoThis/Screens/Discovery/No%20Connection.png)]

#### Events

Events listed below will be formatted as `Category.Action.Label`. `Label` is optional so will sometimes be left blank.

##### Account Actions

- `account.forgot password` - clicks on forgot password
- `account.tap avatar button` - user clicks on the avatar button on the register screen
- `account.provide mobile number` - user provides mobile # on the register screen

##### Campaign Actions

- `campaign.submit signup.:campaign_id` - submits campaign sign up for campaign `:campaign_id`
- `campaign.submit reportback.:campaign_id` - submits campaign reportback for campaign `:campaign_id`

##### User Behavior

- `behavior.load more photos` - user loads more photos than the preset (not implemented in iOS)
- `behavior.expand campaign cell:campaign_id` - user expands campaign cell
- `behavior.collapse campaign cell:campaign_id` - user collapses campaign cell (note that we're only tracking when the user deliberately taps on a campaign cell to collapse it, **not** when a user opens cell A, scrolls down, and opens cell B, *automatically* collapsing cell A.)
- `behavior.share photo` - user shares photo
- `behavior.log out` - user logs out
- `behavior.tap on feedback form` - taps on feedback form
- `behavior.tap on ideas form` - taps on the UGC ideas form
- `behavior.tap on privacy policy` - taps on privacy policy
- `behavior.tap on review app button` - taps on review app in app store button 
- `behavior.tap on notif switch` - taps on notifications switch in Settings
