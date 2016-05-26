https://app.dosomething.org

|        | Download           | Code  |  POST Source
| ---        | ---           | ---  | ---
Android | [Google Play](https://play.google.com/store/apps/details?id=org.dosomething.letsdothis) | [Github](https://github.com/DoSomething/LetsDoThis-android) | `mobileapp_android`
iOS | [App Store](https://itunes.apple.com/us/app/dosomething-take-action-on/id998995766?ls=1&mt=8) | [Github](https://github.com/DoSomething/LetsDoThis-iOS)  | `letsdothis_ios`

## News

News posts are managed via our [LDT News Wordpress site hosted on Pantheon](https://github.com/DoSomething/LetsDoThis-News/wiki).

## Actions

All Actions map to terms in our Cause taxonomy vocabulary. For each Cause, we display 
all active Campaigns (excluding SMS Games) tagged with the Cause (could be Primary or Secondary).

## API 

### Campaign properties

- `cover_image.default.sizes.landscape.uri` - URL of Campaign Cover Image
- `title`
- `tagline` -- (*Call to Action* in Phoenix admin)
- `solutions.copy.raw` -- 1st solution statement (*Solution Statement* in Phoenix admin)
- `solutions.support_copy.raw` -- 2nd solution statement (*Solution Support Statement* in Phoenix admin)
- `reportback_info.noun`
- `reportback_info.verb`

The *"When you're done, submit your photo..."* text displayed on the Campaign screen hardcoded in app code and displayed on every campaign. Not taken from web anywhere.

### Galleries

Photos should infinite scroll.

Android accomplishes this by querying for photos 20 at a time and when the scroll nears the end of the list of photos, it'll query for 20 more. It first queries for and displays photos that have the `promoted` status, then followed by photos with the `approved` status.

iOS is currently hardcoded to display the [first 50 approved or promoted](https://github.com/DoSomething/LetsDoThis-iOS/wiki/DS-API#campaign).

## Push Notifications

For push notifications, we'll be using [Parse](https://parse.com/).

#### Register for Push Notifications

1. Initialize Parse on the app
2. Get the Parse installation ID
3. Submit the Parse installation ID to the [PUT /users/:user_id](https://github.com/DoSomething/northstar/wiki/Spec#updating-a-user) endpoint, including the installation ID in the request body under `parse_installation_ids`.


## Google Analytics

### Screen Names

#### News
- `news`
- `webview` (When viewing the full article -- Android only)

#### Actions

##### Android
- `causes`
- `causes/:cause_id`

##### iOS
- `cause-list`
- `taxonomy-term/:id`

####  Campaign 

##### Android
- `campaign/:id/completed`
- `campaign/:id/proveit`
- `campaign/:id/pitch`
- `campaign/:id/reportbackform`

##### iOS
- `campaign/:id`
- `campaign/:id/action-guides`
- `campaign/:id/attachment/:attachment_id`

Our Campaign screen is rendered as React Native Component, we're currently not tracking screen name down to user's activity status like we are Android.

#### Profile

- `user-profile/self` 
- `user-profile/:id` 
- `settings` 

#### Onboarding / Login

- `onboarding-first` 
- `onboarding-second` 
- `user-connect`
- `user-login`
- `user-register`

#### Error
- `epic-fail`

### Events

Events listed below will be formatted as `Category.Action.Label`. `Label` is optional.

#### Account
- `account.forgot password` 
- `account.tap avatar button` 
- `account.provide mobile number` 

#### News
- `news.read.:news_id`
- `news.share.:news_id`
- `news.take action.:news_id` (Android only)

#### Campaign
- `campaign.submit signup.:campaign_id` 
- `campaign.submit reportback.:campaign_id` 
- `campaign.download.:campaign_id.:attachment_id` (iOS only)

#### User Behavior
- `behavior.share photo` 
- `behavior.log out` 
- `behavior.tap on feedback form` 
- `behavior.tap on ideas form`
- `behavior.tap on privacy policy` 
- `behavior.tap on review app button`
- `behavior.tap on terms of service` (iOS only)

## Secret Values

Values for API keys and Facebook App secrets are documented in this private repo: https://github.com/DoSomething/ServerConfig/wiki/3.0-Mobile-app:-Let's-Do-This