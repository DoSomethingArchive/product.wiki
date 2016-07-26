![](https://cloud.githubusercontent.com/assets/12396076/17087416/4343dc36-51d7-11e6-9db0-0db95321048d.png)

# Tool

Some campaigns require a location finder -- a tool for members to figure out where to send a donated or created item, like birthday cards or period products. 

On a map like the one above, members can click on the dot nearest their hometown and find the name of an organization accepting their donations. To create this map for the web experience, we use Carto. (There is a different method used for members to find a location over SMS.)

You can login at: https://nmody.carto.com/login. The username is admin@dosomething.org and the password is stored in LastPass. This software was previously called CartoDB.

# Set Up CSV

Maps are created from datasets, which are created from CSVs. Once the campaign lead has created the list of shelters, they should share you on a Google Spreadsheet or CSV using [this template](https://trello.com/c/Rpjz8hQd/1562-location-finder-request-template) on the FRUGS board. The CSV should be in the following format:
* All fields should have data included. No fields should be blank, except for if address line 2 is not needed.
* All data should be formatted the same way (two letter abbreviations for states, or all states written out, for example).
* The zip code field should include leading zeroes. Please make sure that you have changed the format of the content in this field to "zip code."
* The CSV must include street address, city, state/province, zip code, and country.
* There should be no typos, all content in spreadsheet should be double checked for correct spelling and grammar (including capitalizations).

Once they give you this CSV, download it into Excel and concatenate Address Line 1 and Address Line 2, so that content from both of these fields are in one field (column title: Address), and separated by a ", " (ex. If address line 1 says, "2405 Main Street" and address line 2 says "Suite 304", concatenation should bring together both pieces of content as "2405 Main Street, Suite 304".) First Name and Last Name fields should also be concatenated to be listed under a column titled Contact Name.

# Upload Dataset and Create Map



# Quirks

* zoom in
* The best way to map locations from a CSV onto a map is to geo-locate off the zipcode, vs. a street address. This works well because zip codes are always unique, while the Carto software has some issues differentiating "
zip code v. street address geolocation
* 

# Updating During Campaign



# Documentation + Support

As we pay for the software, we have some level of customer support. Use it!

Like other softwares that we purchase, Carto has a ton of existing documentation in both [their site](https://carto.com/docs/) and in [forums](http://gis.stackexchange.com/questions/tagged/carto). Use it! 
