### Changing Member Count at the Bottom of Phoenix-ashes Campaign Pages
1. Update can be made here: https://www.dosomething.org/admin/config/dosomething/dosomething_user

### Changing Member Count on Phoenix-next
1. Update made here: https://github.com/DoSomething/phoenix-next/blob/df641d80ee70ed214328d3d3553a3db631b6e548/resources/assets/components/Page/LandingPage/LandingPage.js#L90-L93

### Change Member Count on `/register` Page
1. Update made here: https://github.com/DoSomething/northstar/blob/d847658f45e9eda61f55e48dd12fa0eb992618e5/resources/lang/en/auth.php#L18

### Changing Member Count in Onboarding
1. Go to the [Phoenix Repo](https://github.com/DoSomething/phoenix)
2. Click on [lib](https://github.com/DoSomething/phoenix/tree/dev/lib)
3. Click on [themes/dosomething/paraneue_dosomethin](https://github.com/DoSomething/phoenix/tree/dev/lib/themes/dosomething/paraneue_dosomething)
4. Click on [js](https://github.com/DoSomething/phoenix/tree/dev/lib/themes/dosomething/paraneue_dosomething/js)
5. Click on [components](https://github.com/DoSomething/phoenix/tree/dev/lib/themes/dosomething/paraneue_dosomething/js/components)
6. Find [ReportbackItemsSlide.js](https://github.com/DoSomething/phoenix/blob/dev/lib/themes/dosomething/paraneue_dosomething/js/components/ReportbackItemsSlide.js)
7. Click the pencil in the top right to edit the file
8. Make the change
9. When you're done, scroll to the bottom and name your branch. **It auto defaults to naming your own branch, because your change needs to be approved by a developer before it's applied to the actual site code**. You should give your branch a descriptive name.
10. Fill out the 'Update' and 'Description' field as well. These could be similar to the branch name and provides more context to the change.
11. Click 'Commit Changes'
12. Assign to a developer and create pull request
13. Once you've received approval, then you merge the pull request. Confirm merge.
14. Then you delete your branch
15. Go to the #deploys channel and release your patch: @george release phoenix patch
16. This will put your change onto staging.dosomething.org
17. Check your change
18. Sync w/ Jen or Mike if you need this deployed to Thor and Production. Otherwise, this change will appear after the next production deploy (M-Th, 930am)

