Our campaigns have the ability to exist in four languages:

- English - In US English with US-centric content (especially facts).
- Global English - In US English with globally relevant content (i.e. Global facts vs. US facts, limited US-centric references, etc.). Note: These are still in the DS tone (i.e. includes "Ben-isms").
- Brazilian Portuguese - In Brazilian Portuguese with Brazilian-centric content.
- Mexican Spanish - In Mexican Spanish with Mexican-centric content.

The translate tab can be used to translate campaign specific content that lives on the node (i.e.Problem Fact, Stuff You Need, Report Back Noun, etc.). All other content on the campaign template that isn't pulled from the fields within the content type are translated via [POEditor](https://poeditor.com) (i.e. The Problem, STEP TWO: PLAN IT, etc.).

The translate tab is the source of truth for which translations of a campaign exist and are published. Note: even if a translation of a node is published, if the node itself is unpublished non-admin users will get 404'd.

![image](https://cloud.githubusercontent.com/assets/6330971/11752040/4c76b842-a00b-11e5-8cf3-97a7e02a9739.png)

###Adding a translation

To add a translation, click "add" in the operations column of `/node/[nid]/translate`. 

![image](https://cloud.githubusercontent.com/assets/6330971/11751386/340d4518-a007-11e5-9430-38ea8edd4fc3.png)

You will then be taken to the `/edit/` view of the campaign specifically for that language's translation. All of the content from the source language - the original language the campaign was created in - will be copied over into this translation's fields for your translating convenience.

The translation will not exist until you save the edit form.

Any changes you make to content with a field of a specific translation will only effect that translation and not any other translations that exist for that node. For example, if you are adding a Global English translation to a campaign and you remove a word in the Call to Action, this word will still exist in the Call to Action for the US English translation. 

*Note: There is one major exception to this rule*: Any changes made to fields that have "(all languages)" next to the field title will persist across _all translations_. For example, if you change the Cause taxonomy while creating a translation, it will change the Cause taxonomy for the campaign itself and every translation it exists in.

![image](https://cloud.githubusercontent.com/assets/6330971/11751364/140163e4-a007-11e5-999b-520ff57303c0.png)

###Editing a translation

To edit a translation, click "edit" in the operations column of `/node/[nid]/translate`.

![image](https://cloud.githubusercontent.com/assets/6330971/11751701/11247ca4-a009-11e5-98a8-bf72b903f1bf.png)

Here you can then edit a campaign as you normally would. 

Note: If a campaign exists in multiple translations, any edits you would like to make will need to made in all translations. I.e. if you noticed a typo in the Call to Action of both a US English translation of a campaign _and_ the Global English translation of a campaign, you would have to edit the field in both the US English translation _and_ the Global English translation. This is why for editing purposes it is always best to make sure that the Source Language translation (generally US English) of the campaign is copy edited and completed first before adding any other translations.

###Publishing a translation

Once you have added and edited and translation you're all set to publish it. In the edit view of the translation, scroll down to the bottom to the Translation menu and enable the checkbox "This translation is published". You must then save the form in order for the translation to be published. Again, users will not be able to access the translation if the node itself is unpublished.

In order to unpublish a translation, simply disable this checkbox.

![image](https://cloud.githubusercontent.com/assets/6330971/11751838/12f24560-a00a-11e5-8d74-be32c77884e4.png)

Note: not all roles have the permission to perform this action.

###Deleting a translation

In order to delete a translation go to the edit view of a translation, scroll all the way to the bottom and click on the Delete Translation button.

![image](https://cloud.githubusercontent.com/assets/6330971/11751919/ae4f6a10-a00a-11e5-93ff-7efea0449ec8.png)

You'll then be asked to confirm your decision to delete the translation. If you are sure you want to delete, click the Delete button.

![image](https://cloud.githubusercontent.com/assets/6330971/11751935/c939cbf4-a00a-11e5-9e80-f786a7e482a9.png)

Since this action cannot be undone, only delete a translation if you are absolutely sure you want to. If you don't want users to view a translation at this time, you can always just unpublish it.