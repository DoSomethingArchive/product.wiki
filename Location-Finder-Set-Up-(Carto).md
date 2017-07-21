![](https://cloud.githubusercontent.com/assets/12396076/17087416/4343dc36-51d7-11e6-9db0-0db95321048d.png)

# Tool

Some campaigns require a location finder -- a tool for members to figure out where to send a donated or created item, like birthday cards or period products. 

On a map like the one above, members can click on the dot nearest their hometown and find the name of an organization accepting their donations. To create this map for the web experience, we use Carto. (There is a different method used for members to find a location over SMS.)

You can login at: [carto.com/login](carto.com/login). The username is admin@dosomething.org and the password is stored in LastPass. This software was previously called CartoDB.

# Set Up CSV
Maps are created from datasets; in our case, our datasets are in CSV files. Once the campaign lead has created the list of shelters, they should share you on a Google Spreadsheet or CSV using [this template](https://trello.com/c/Rpjz8hQd/1562-location-finder-request-template) on the FRUGS board. 

Once they give you this CSV, download, and do some additional cleaning on the file. It should have already been reviewed by the time you receive it. The CSV should be in the following format:

* All fields should have data included. No fields should be blank, except for if address line 2 is not needed.
* All data should be formatted the same way (two letter abbreviations for states, or all states written out, for example).
* The zip code field should include leading zeroes. Please make sure that you have changed the format of the content in this field to "zip code."
* The CSV must include street address, city, state/province, zip code, and country.
* There should be no typos, all content in spreadsheet should be double checked by the campaign lead for correct spelling and grammar (including capitalizations).
* If not already present, add a column, Country, and populate it with United States

Recommended Additional Cleanings:
* [Trim fields](https://www.ablebits.com/office-addins-blog/2016/11/16/excel-trim-function/)
* [Make sure leading zero in the zip is showing up](https://www.extendoffice.com/documents/excel/1778-excel-delete-keep-leading-zeros.html)
* Check "extension" language for the phone number (looking for consistency) - folks submit ext., x, extension. Pick one
* Check phone number is formatted the same
* General capitalization

Google is a good resource for ways to clean an Excel file quickly, but the Data team is also a good resource.

So that all of these pieces of information can be displayed in one line in the info window:

![](https://cloud.githubusercontent.com/assets/12396076/17153902/c294ec0c-534c-11e6-9357-35d17e653083.png)

You'll need to do some Excel work - I would recommend watching some videos on How to Concatenate in Excel.

1. Create a column called Full Address
2. [Concatenate](https://www.ablebits.com/office-addins-blog/2015/07/15/excel-concatenate-strings-cells-columns/) Address Line 1 and Address Line 2, so that content from both of these fields are in one field 
3. ex. If address line 1 says, "2405 Main Street" and address line 2 says "Suite 304", concatenation should bring together both pieces of content as "2405 Main Street, Suite 304".) 
4. Create a column called Contact Name
5. First Name and Last Name fields should also be concatenated to be listed under a column titled Contact Name. 
6. Create a column called City_State_Zip
7. Concatenate City, State, and Zip Code so they all appear under one column header in this format: "Avon, CT 06001"

Do not delete any of the fields you concatenated.

# Upload Dataset and Create Map (the below might not be that up to date - refer to Carto documentation!)

Log in to Carto and at the top of the page, choose "Your Datasets" from the menu. 

![](  https://cloud.githubusercontent.com/assets/12396076/17155689/318145aa-5354-11e6-8543-d04e659e7d84.png)

Click the New Dataset button and upload your file by clicking Connect Dataset. Go back to the dashboard, look in the top nav drop-down and click the New Map button. You'll be prompted to choose which dataset to use for this map, and then click Create Map.

Toggle to the "Data View" at the top of the page. On one of the column headers, you'll see an Orange "GEO" rectangle -- click on it. Here is where you can decide how to georeference your data set. Choose "Postal Codes" and then use the drop down menus to select the appropriate columns for both questions. Click the checkbox next to "Override all values. Geocode all your rows, even those with geometry data" and then click CONTINUE.

![](https://cloud.githubusercontent.com/assets/12396076/17154214/00e78a90-534e-11e6-93ec-ab7acf218475.png)

Sometimes not all the rows will be geo-coded via Postal Codes, you might have to use a different option to geo-code.

1. Title the map and add a description using the copy provided by the campaign lead in the Trello card. You can edit the map name and description by clicking "Edit metadata" in the top left corner of the Map View.
2. In "Options" in the bottom left corner, these should all be turned on: fixed title, fixed description, zoom, legends, full screen.
3. On the right of the screen, yo'll see a gray menu bar, with several icons (a paintbrush, speech bubble, CSS note, etc.) -- click the one that looks like the speech bubble (named infowindow) and turn "on" all the fields that you would want a member to see if they clicked on one of the dots on the map. If you would like the title of the field to appear in the window, add a check to the "title" box next to the toggle switch. (For example, you could have "title" show for address, but no for city, state, and zip code.) Once you have turned on the correct fields and title fields, rearrange the fields so that they appear in the order you want in the info window.

![](https://cloud.githubusercontent.com/assets/12396076/17153388/8e074b26-534a-11e6-91a2-8e0bd6153e2a.png)

4. Make sure that the infowindow will appear when you "Click" and you haven't set settings for "Hover" -- this map needs to work even if people access it on mobile web.
5. If you want, you can click the paintbrush icon in the same gray menu and change the color and size of the dots on the map.
6. Click into a few (around 10) of the map's dots and ensure that they are placed where they should be.
7. Publish the map using the button in the top right corner of the Map View. Share the link with the campaigns lead to publish on the site. You should click on "Go to map" on the Embed It option -- share that URL with the campaign lead.

# Quirks

* Weirdly, if you are very zoomed into the map as the map creator, that "very zoomed in" view is what is going to appear for folks accessing the map through the link in step 7 above. Always make sure that you've zoomed out the correct amount when exiting the Carto software application.

* The best way to map locations from a CSV onto a map is to geo-reference off the zipcode in the CSV, vs. a street address. This works well because zip codes are always unique, while the Carto software has some issues differentiating "Avon, CT" from "Avon, OH." 😒 
*

# Updating During Campaign

During the campaign, drop off locations might opt-in to receive items or opt-out because they have received too many 😱 . It's helpful for a campaign lead to have edit access to the rows on the map. To add or delete a row, you can direct them to the Data View of their Map.

On the far left of any row, you can hover over the empty cell and bring up a menu to add or delete a new row.

![](https://cloud.githubusercontent.com/assets/12396076/17155840/d3042b90-5354-11e6-8076-1d13f768dcdb.png)

Woot! 🎉 

# Allowing Users to Toggle Between Two Datasets (Layers)

Say you wanted to show two different sets of data, Data A and Data B, and allow the user to toggle between them. You totally can!

* Follow the instructions above for uploading datasets
* Create the map with the first dataset
* In the right section, click Add a Layer

![screen shot 2016-10-26 at 2 35 12 pm](https://cloud.githubusercontent.com/assets/2658867/19740037/2f9cc00a-9b8b-11e6-9194-21040121d3fe.png)

*  Select the second dataset
* You know should see both datasets on the map. To turn on toggle, follow the next steps.
* Click Options in the bottom right.
* Make sure "Layer Selector" is turned on (blue)

![screen shot 2016-10-26 at 2 50 10 pm](https://cloud.githubusercontent.com/assets/2658867/19740108/821df740-9b8b-11e6-92e8-df13de6cef6b.png)

* You should see "Visible Layers" in the top section of your map
* Click "Publish" in the top right
* Copy and paste the link in a new tab; try out your toggle!

Note:
* You can't change the text of "Visible Layers"
* If you want to change what the layer name appears as on the toggle, you need to change the name of the Dataset(s)
* If you want to default show a specific layer, you'll need to hide the layer from the right sidebar.

![screen shot 2016-10-26 at 2 39 51 pm](https://cloud.githubusercontent.com/assets/2658867/19740094/6c175be4-9b8b-11e6-9328-375311ecebf6.png)


# Documentation + Support

As we pay for the software, we have some level of customer support. Use it a lot!

Like other softwares that we purchase, Carto has a ton of existing documentation in both [their site](https://carto.com/docs/) and in [forums](http://gis.stackexchange.com/questions/tagged/carto). Use it! 
