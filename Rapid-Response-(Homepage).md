# What You Need

In the past, we have taken over our homepage in two different ways for rapid response. One is the full page takeover like we did for the tragedy in Charleston, SC where we updated the page throughout the day with new quotes and when you clicked on the page, it linked out to a blog post. 

## IMPORTANT THINGS
-**CHECK WHAT KINDS OF URLS WILL BE SENT OUT BECAUSE UTM PARAMETERS COULD AFFECT REDIRECTS AND WHAT SOMEONE SEES.**

-**CHECK WITH MESSAGING FOR NICHE/MOBILE COMMONS IMPACT**
What happened with the last homepage takeover was that "Just to note this here, part of the SMS process errors we saw were related to Gambit having an auth'd session to Phoenix (which worked, but new logins wouldn't during the query URI Fastly issue), and SMS continued to flow until Gambit restarted because of a deploy :puppet: made that initiated a service restart and new Auth request that then didn't go through." (via: https://dosomething.slack.com/archives/devops/p1489002473500810)


[https://www.dosomething.org/charleston](https://www.dosomething.org/charleston)
![](https://cloud.githubusercontent.com/assets/12396076/17086030/aad0f59a-51b5-11e6-985e-98d7fc51faa0.png) 

For a full-page homepage takeover like this, you can refer to this https://github.com/DoSomething/charleston and loop in DevOps as soon as possible. Dave and Morgan have worked on this in the past. Here's an example DevOps request: https://github.com/DoSomething/devops/issues/247 - this issue also includes some of the information about the redirect bugs that popped up. 

You will need to:

1. Create an issue in DevOps - if you will be promoting the URL with UTMs, you will need to include this information in the issue along with a link to https://docs.fastly.com/guides/vcl/miscellaneous-VCL-extensions. 
2. Notify Morgan in the Slack #devops channel
3. Add this to the Tech Dates calendar
4. Keep updating the issue you created with additional information

If you want the content to live on its own page like https://www.dosomething.org/international-womens-day, you will need to submit a separate request, for example: https://github.com/DoSomething/devops/issues/252#issuecomment-295777051

Another is the takeover of one to several tiles on the page, like we did for the tragedy in Orlando, FL, which had a member voices tile alongside 4 tiles housing resources to cope with the tragedy. As as note, the homepage can show either 9 tiles or 5 tiles, depending on how many campaigns are referenced on [the backend](https://thor.dosomething.org/us/node/1141/edit) of the site.

*Note:* this is a quick recreation of the Orlando homepage for the purposes of this guide. On the day itself, we removed the black overlays and copy on the four multicolored resource tiles via Optimizely (ex. We removed "Get Help // Crisis hotlines and other resources to start the healing process."). 
![](https://cloud.githubusercontent.com/assets/12396076/17086286/c80c0388-51bb-11e6-8219-0bc2dcfbf850.png)

After the campaigns and content team has let you know which format they prefer and for which experiences (Should the response appear on the US English, Global English, Brazilian Portuguese, and/or Mexican Spanish translations of the site?), give the appropriate engineers a heads up that you will need their help later in the day.

Make sure that you, the campaigns team, the content team, and the creative team have all synced on the language and aesthetic of the homepage. For example, for the Orlando takeover, the largest tile on the homepage showed the dummy campaign's actual title and call to action while the video played in the background. However, the four resource tiles had the description (ex. Crisis hotlines and other resources to start the healing process) within the image itself, so we turned off the dummy campaign's title and call to action using Optimizely. By syncing on these distinctions up front, you and the creative team will not have to redo assets later in the process. 

The campaign title and call to action can easily be removed within Optimizely's editor by right clicking and removing each of the elements.

# Turning Off the Gradient in Optimizely
1. Create an experiment
2. Click "Options"
3. Select "Experiment CSS"
4. Here's the CSS you will use, replace the # with the number of the tile that you want to remove the gradient on. For example, the big first tile would be a 1

.gallery li:nth-of-type(#) .tile > .wrapper:before { background: none };

Save

# Dummy Campaigns

Currently, the homepage can [only reference](https://www.dosomething.org/us/node/1141/edit) campaign nodes for display. For this reason, to display content that is not a campaign in a tile, you'll need to create "dummy campaigns" to reference on the backend. Note: "dummy campaign" means [creating a campaign](https://www.dosomething.org/us/node/add/campaign) with only the required fields filled out and a cover photo referenced, so that an image appears when the node is referenced on the homepage.

Please ask the design team to upload assets to an [image node](https://www.dosomething.org/us/node/add/image) as they normally would for a campaign header photo for any dummy campaigns you need to create.

Generally, campaign nodes can be referenced on the homepage without being published. It is ideal that the campaigns are never published, because if published, the site will surface the node as it would any other published campaign node (in the finder, in internal search results, on /campaigns). If you find that you do need to publish the campaign (this may be required if you are trying to reference the tile on experiences outside of US EN), you:

- will need to create a "dummy run" for the dummy campaign and all of its translations (campaigns can only be published if they are associated with a run)
- should set a calendar reminder to unpublish the dummy campaign when the homepage is returned to its typical state so that the dummy campaign doesn't continue to appear alongside other published campaigns.

# Video Tiles

If you need a video tile, send the [Charleston video tile node](https://www.dosomething.org/node/5464/edit) to the creative team as an example, and have them send you the link to the image node when all assets have been uploaded. Remind the team that the video must be less than 2 MB to be uploaded to the node.

# Redirects
Most redirects happen in Nightwing, but for Takeover Type 1, you will need to loop in DevOps. Traditionally this has been handled by Morgan. Example issue: https://github.com/DoSomething/devops/issues/247

## Takeover Type 1 (Charleston)
You don't need to create a dummy campaign for this full homepage takeover. You will need a vanity URL like dosomething.org/[name-whatever-you-want] for the day after the homepage takeover so that people can still see our response. 

Again, for a full-page homepage takeover like this, you can refer to this https://github.com/DoSomething/charleston and loop in DevOps as soon as possible. Dave and Morgan have worked on this in the past. Here's an example DevOps request: https://github.com/DoSomething/devops/issues/247. You will need to:

1. Create an issue in DevOps
2. Notify Morgan in the Slack #devops channel
3. Add this to the Tech Dates calendar
4. Keep updating the issue you created with additional information

## Takeover Type 2 (Orlando)

For this type of response, you will likely be linking out from the homepage tiles to other sites. For Orlando, the four resource tiles linked out to three of our blog posts on Medium and one third party site with a list of vigils.

Redirects can only be set up once you have determined both the dummy campaign URL and the destination URL. Once the dummy campaigns are set up, create [a spreadsheet](https://docs.google.com/a/dosomething.org/spreadsheets/d/1JBTiCdBvK3QRz35muLnAewmqxSk0hvIDke-SZd4aQRA/edit?usp=sharing) with both URLs for the DevOps team to reference to set up redirects. If the response is going to be appear on more than one translated experience (GL EN, BR PR, MX SP), make sure that you've taken note of this in the spreadsheet and similarly advised the DevOps team of the global URL needs.

# Test

Once everything is set up, test all redirects and the appearance of the site on both desktop and mobile. If the experience is different around the world, be sure to test using [Torguard](https://github.com/DoSomething/phoenix/wiki/VPN-Server-for-Testing-International-Sites), our VPN service.

# Other Homepage Takeovers
February 2017
![allies_transgender_students_homepage](https://cloud.githubusercontent.com/assets/2658867/23570204/3b6a467c-0031-11e7-8180-6b74bce39dcb.png)

October 2017
![screen shot 2017-10-03 at 4 08 13 pm](https://user-images.githubusercontent.com/2658867/31146907-1be58140-a856-11e7-9474-4a10f7418752.png)

