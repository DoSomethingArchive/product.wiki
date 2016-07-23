# About the Tool

[Optimizely](https://www.optimizely.com/) is a powerful took meant to run A/B tests. At Do Something, we use it to run A/B tests on everything from content to photos (often to improve the conversion rate from the pitch page to the action page) as well as for small "hacks" around the site where something needs to be amended on one campaign, or to fix a bug in production. Proportionally, Optimizely should mostly be used for the former, and sparingly for the latter, but it's a handy tool in a pinch!

# Documentation

Optimizely has extremely [robust documentation and forums](https://community.optimizely.com/?type=recent-threads) to answer most all questions about the product. Be sure to Google Search using Optimizely specific terms uses to elicit relevant results (ex. goals, new element, variation, etc.). 

# Quirks

* If you are logged in to Do Something in your browser, the editing view of Optimizely will show you the Do Something page in the logged in view. If you are logged into Do Something in your browser as an admin, the editing view of Optimizely will show you the Do Something page in the logged in admin view, and so on.
* Once you start a test in Optimizely, it takes a least a couple of minutes to appear on production. Don't fret! Walk away and come back to make sure the test has gone live on production.
* Optimizely loads after the page loads. Therefore sometimes, before the test loads, the page will flash with the original content before showing the test content. This "flash" should be minimized as much as possible, so that visitors to the page are responding to the content of the test vs. its implemntation. One important thing to do to minimize this flashing is to reduce the number of tests running at a time. Further steps that can be taken (and have been taken previously) are documented [here](https://github.com/DoSomething/phoenix/issues/6297)
* Typically, Optimizely should be turned off on Thor (it messes with the automated Ghost Inspector tests that run). However, sometimes after Thor is refreshed with production content, it gets turned off. It can be turned off [here](https://thor.dosomething.org/admin/config/system/optimizely) by unchecking the "Homepage" row.

# A/B Testing

## Testing Philosophy

A few important tenets to keep in mind about running tests:

* Before creating a test, determine what it is you want to see change, and to what degree by setting a goal (ex. I want to increase pitch page conversion by 5%.) Metrics for goals should be based on what's important to the organization. The degree to which you need to see a change should be set based on the amount of effort the variation will take to implement. (ex. If you're testing an entirely new pitch page configuration, that will require a great deal of product and tech team, so 
* We should only test things that we would actually do. If we wouldn't be comfortable rolling out the winning variation of a test, it's not worth testing.
* Test variations should be distinct. (ex. Testing language like "DO IT" vs. "DO THIS" would be much less likely to show a difference than an experiment testing "SIGN UP" vs. "I'M IN", which are very distinct from each other.)
* Test variations need a decent amount of traffic to achieve statistically significant results in a reasonable amount of time. The more variations of a test, the more time time is required to achieve a conclusive result. Try to run tests on pages (or sets of pages) that get high traffic and limit the number of test variations based on how much time you have to achieve a result. 

## Testing + Results

* Tests and hacks must be set up within the [Phoenix Testing](https://app.optimizely.com/projects/2090121062/experiments) project in Optimizely. This is the only project enabled to run tests on production.
* Before you set up a test, figure out if you need help from a dev to write JavaScript to amend the page. For changing colors, content, sizes, and placements of page elements you are _typically_ fine to run the test with just the insight of the product team. Any additions of new elements, changes that require if/then statements, and/or  test that break the template (which should be _very_ rare) will require a dev, and should therefore be planned more in advance.
* A test is only as good as how it is tracked. Make sure that the goals you track will allow you to compare the variations to the original (for example, if you are testing the performance of new elements on the page, how will you compare users' behavior to behavior on the original page without the elements?).

## Testing Checklist
- Name the test descriptively and accurately.
- Implement changes on page or implement Javascript on page.
- Rename variations appropriately, so that the results will be easy to read.
- Include and exclude URLs that the test should run on.
- Allocate traffic to the variations accordingly.
- Set up goals for the test to measure results.
- Start the experiment and after 5 minutes, check one URL that it should be running on and one URL that it shouldn't be to ensure that it's set up and turned on correctly.
- Set a calendar reminder to make sure that you turn off the test when you need to.
- Alert @memberfacing in Slack that you've started a test so that a) they will know why they are seeing something different on the page then they would normally and b) to report any changes in behavior they see resulting from the test (good or bad).
-- After a few hours, check the experiment results to ensure that the goals are being tracked correctly, ensuring they were set up correctly from a technical and methodological perspective.

# Hacking

## Hack Best Practices
* Document the hack that you made in a public Slack channel so that people know it was made and why they are seeing behavior different than what is written in the code.
* Add a calendar reminder for yourself to turn off the hack when it is no longer needed.
* Make sure that global URLs are considered when setting up the hack -- does the hack need to appear on translations of the campaign as well?
* Typically, a hack will be something that we want 100% of traffic to see. Make sure to change the traffic allocation of the test to 100% on the variation vs. the original when setting up a hack.

