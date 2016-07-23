# About the Tool

[Optimizely](https://www.optimizely.com/) is a powerful took meant to run A/B tests. At Do Something, we use it to run A/B tests on everything from content to photos (often to improve the conversion rate from the pitch page to the action page) as well as for small "hacks" around the site where something needs to be amended on one campaign, or to fix a bug in production. Proportionally, Optimizely should mostly be used for the former, and sparingly for the latter, but it's a handy tool in a pinch!

# A/B Testing

## Testing Philosophy

A few important tenets to keep in mind about running tests:

* Before creating a test, determine what it is you want to see change, and to what degree by setting a goal (ex. I want to increase pitch page conversion by 5%.) Metrics for goals should be based on what's important to the organization. The degree to which you need to see a change should be set based on the amount of effort the variation will take to implement. (ex. If you're testing an entirely new pitch page configuration, that will require a great deal of product and tech team, so 
* We should only test things that we would actually do. If we wouldn't be comfortable rolling out the winning variation of a test, it's not worth testing.
* Test variations should be distinct. (ex. Testing language like "DO IT" vs. "DO THIS" would be much less likely to show a difference than an experiment testing "SIGN UP" vs. "I'M IN", which are very distinct from each other.)
* Test variations need a decent amount of traffic to achieve statistically significant results in a reasonable amount of time. The more variations of a test, the more time time is required to achieve a conclusive result. Try to run tests on pages (or sets of pages) that get high traffic and limit the number of test variations based on how much time you have to achieve a result. 

## Testing + Results

* 

# Hacking

## Hack Best Practices
* Document the hack that you made in a public Slack channel so that people know it was made and why they are seeing behavior different than what is written in the code.
* Add a calendar reminder for yourself to turn off the hack when it is no longer needed.
* Make sure that global URLs are considered when setting up the hack -- does the hack need to appear on translations of the campaign as well?

# Documentation

Optimizely has extremely [robust documentation and forums](https://community.optimizely.com/?type=recent-threads) that can  be used to answer most all questions about the product. Be sure to Google Search using the terms that Optimizely uses to elicit results (ex. goals, new element, variation, etc.). 

# Quirks

* If you are logged in to Do Something in your browser, the editing view of Optimizely will show you the Do Something page in the logged in view. If you are logged into Do Something in your browser as an admin, the editing view of Optimizely will show you the Do Something page in the logged in admin view, and so on.
* Once you start a test in Optimizely, it takes a least a couple of minutes to appear on production. Don't fret! Walk away and come back to make sure the test has gone live on production.
* Optimizely loads after the page loads. Therefore sometimes, before the test loads, the page will flash with the original content before showing the test content. This "flash" should be minimized as much as possible, so that visitors to the page are responding to the content of the test vs. its implemntation. One important thing to do to minimize this flashing is to reduce the number of tests running at a time. Further steps that can be taken (and have been taken previously) are documented [here](https://github.com/DoSomething/phoenix/issues/6297)
* Typically, Optimizely should be turned off on Thor (it messes with the automated Ghost Inspector tests that run). However, sometimes after Thor is refreshed with production content, it gets turned off. It can be turned off [here](https://thor.dosomething.org/admin/config/system/optimizely) by unchecking the "Homepage" row.