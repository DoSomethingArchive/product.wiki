# What You Need

In the past, we have taken over our homepage in two different ways for rapid response. One is the full page takeover like we did for the tragedy in Charleston, SC.

[dosomething.org/charleston](dosomething.org/charleston)
![](https://cloud.githubusercontent.com/assets/12396076/17086030/aad0f59a-51b5-11e6-985e-98d7fc51faa0.png) 

Another is the takeover of one to several tiles on the page, like we did for the tragedy in Orlando, FL, which had a member voices tile alongside 4 tiles housing resources to cope with the tragedy. As as note, the homepage can show either 9 tiles or 5 tiles, depending on how many campaigns are referenced on [the backend](https://thor.dosomething.org/us/node/1141/edit) of the site.

*Note:* this is a recreation of the homepage for the purposes of this guide. On the day itself, we removed the black overlays and copy (ex. "Orlando: Get Help // Crisis hotlines and other resources to start the healing process.") on the four resource tiles to the left of the black tile via Optimizely. 
![](https://cloud.githubusercontent.com/assets/12396076/17086286/c80c0388-51bb-11e6-8219-0bc2dcfbf850.png)

After the campaigns and content team has let you know which format you'll need to set up and for which experiences (Should the response appear on the US English, Global English, Brazilian Portuguese, and/or Mexican Spanish translations of the site?), give the appropriate engineers a heads up that you will need their help later in the day.

Make sure that you, the campaigns team, the content team, and the creative team have all synced on the language and aesthetic of the homepage. For example, for the Orlando takeover, the largest tile on the homepage showed the dummy campaign's actual title and call to action while the video played in the background. However, the four resource tiles had the description (ex. Crisis hotlines and other resources to start the healing process) within the image itself, so we turned off the dummy campaign's title and call to action using Optimizely. By syncing on these distinctions up front, you and the creative team will not have to redo assets later in the process. 

# Dummy Campaigns

Currently, the homepage can [only reference](https://www.dosomething.org/us/node/1141/edit) campaign nodes for display. For this reason, to display content in tiles, you'll need to create "dummy campaigns" to reference on the backend. Note: "dummy campaign" means [creating a campaign](https://www.dosomething.org/us/node/add/campaign) with only the required fields filled out, and a cover photo referenced, so that an image appears when the node is referenced on the homepage.

Please ask the design team to upload assets to an [image node](https://www.dosomething.org/us/node/add/image) as they normally would for a campaign header photo.

Generally, campaign nodes can be referenced on homepage without being published. This is ideal, because if published, the site will surface the node as it would any other published campaign node (in the finder, in internal search results, on /campaigns). If you find that you do need to publish the campaign (this may be required if you are trying to reference the tile on experiences outside of US EN, you:

- will need to create a "dummy run" for the dummy campaign and all of its translations (campaigns can only be published if they are associated with a run)
- should set a calendar reminder to unpublish the dummy campaign when the homepage is returned to its typical state so that the dummy campaign doesn't continue to appear alongside other published campaigns.

# Video Tiles

If you need a video tile, send the [Charleston video tile node](https://www.dosomething.org/node/5464/edit) to the creative team as an example, and have them send you the link to the node when all assets have been uploaded. Remind them that the video must be less than 2 MB to be uploaded to the node.

# Redirects

Currently, redirect requests go to Morgan and/or the DevOps team to set up in Fastly.

## Takeover Type 1 (Charleston)

A vanity URL like dosomething.org/[name] needs to be set up to redirect people hitting the homepage URL to the voices screen. Generally, the URL is one that lives on even if the homepage is returned to normal -- as in, people can still access dosomething.org/charleston to see our response to the tragedy. (Dave, can you make this part make more sense? What exactly does that vanity URL point at?)

## Takeover Type 2 (Orlando)

For the four resource tiles, we linked out to three of our blog posts on Medium and one third party site aggregating a list of vigils. Once the dummy campaigns were set up (redirects can only be set up once you have determined both the dummy campaign URL and the destination URL) create [a spreadsheet](https://docs.google.com/a/dosomething.org/spreadsheets/d/1JBTiCdBvK3QRz35muLnAewmqxSk0hvIDke-SZd4aQRA/edit?usp=sharing) with both URLs for the DevOps team to reference. If the response is going to be appear on more than one experience (GL EN, BR PR, MX SP), make sure that you've taken note of this in the spreadsheet and similarly advised the DevOps team of the global URL needs.

# Optimizely

For the second type of homepage takeover, we used Optimizely to remove the campaign title, call to action, and black overlays (with the help of a dev) from the four resource tiles to the left of the black tile. The campaign title and call to action can easily be removed within Optimizely's editor by right clicking and removing each of the elements on the page. The removal of the black overlay requires CSS from a dev:

`.finder--results .gallery.-featured li:nth-of-type(2) .wrapper:before {
  background-image: none !important;
}`

(Dave, I think this CSS is only for tile 2 -- can you amend it to be more versatile?)

# Test

Once everything is set up, test all redirects and the appearance of the site on both desktop and mobile. If the experience is different around the world, be sure to test using [Torguard](https://github.com/DoSomething/phoenix/wiki/VPN-Server-for-Testing-International-Sites), our VPN service.
