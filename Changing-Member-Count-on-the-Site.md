### Changing Member Count at the Bottom of Phoenix-ashes Campaign Pages
* Update can be made here: https://www.dosomething.org/admin/config/dosomething/dosomething_user

### Changing Member Count on Phoenix-next
* [Go to the PN repo](https://github.com/DoSomething/phoenix-next/) 
* Search for `million` in the search bar
* Look for the correct text to update. Click into that
* Follow the instructions at the bottom of this page to edit the code (`Updating the Code`)

### Change Member Count on `/register` Page
* [Go to the Northstar repo](https://github.com/DoSomething/northstar/)
* Search for `million` in the search bar
* Look for the correct text to update. Click into that
* Follow the instructions at the bottom of this page to edit the code (`Updating the Code`)

### Changing Member Count in Onboarding
1. Go to the [Phoenix Repo](https://github.com/DoSomething/phoenix)
2. Click on [lib](https://github.com/DoSomething/phoenix/tree/dev/lib)
3. Click on [themes/dosomething/paraneue_dosomethin](https://github.com/DoSomething/phoenix/tree/dev/lib/themes/dosomething/paraneue_dosomething)
4. Click on [js](https://github.com/DoSomething/phoenix/tree/dev/lib/themes/dosomething/paraneue_dosomething/js)
5. Click on [components](https://github.com/DoSomething/phoenix/tree/dev/lib/themes/dosomething/paraneue_dosomething/js/components)
6. Find [ReportbackItemsSlide.js](https://github.com/DoSomething/phoenix/blob/dev/lib/themes/dosomething/paraneue_dosomething/js/components/ReportbackItemsSlide.js)


### Updating the Code
1. Click the pencil in the top right to edit the file
2. Make the change
3. When you're done, scroll to the bottom and name your branch. **It auto defaults to naming your own branch, because your change needs to be approved by a developer before it's applied to the actual site code**. You should give your branch a descriptive name.
4. Fill out the 'Update' and 'Description' field as well. These could be similar to the branch name and provides more context to the change.
5. Click 'Commit Changes'
6. Assign to a developer and create pull request
7. Once you've received approval, then you merge the pull request. Confirm merge.
8. Then you delete your branch
9. Go to the #deploys channel and release your patch: @george release phoenix patch
10. This will put your change onto staging.dosomething.org
11. Check your change
12. Sync w/ Jen or Mike if you need this deployed to Thor and Production. Otherwise, this change will appear after the next production deploy (M-Th, 930am). If it's Phoenix-next or Northstar, it'll show up during that next deploy!

