Our campaigns have the ability to exist in four languages:

- English - In US English with US-centric content (especially facts).
- Global English - In US English with globally relevant content (i.e. Global facts vs. US facts, limited US-centric references, etc.). Note: These are still in the DS tone (i.e. includes "Ben-isms").
- Brazilian Portuguese - In Brazilian Portuguese with Brazilian-centric content.
- Mexican Spanish - In Mexican Spanish with Mexican-centric content.

The translate tab is the source of truth for which translations of a campaign exist and are published. Note: even if a translation of a node is published, if the node itself is unpublished non-admin users will get 404'd.

###Adding a translation

To add a translation, click "add" in the operations column of `/node/[nid]/translate`. 

![image](https://cloud.githubusercontent.com/assets/6330971/11751386/340d4518-a007-11e5-9430-38ea8edd4fc3.png)

You will then be taken to the `/edit/` view of the campaign specifically for that language's translation. All of the content from the source language - the original language the campaign was created in - will be copied over into this translation's fields for your translating convenience.

The translation will not exist until you save the edit form.

Any changes you make to content with a field of a specific translation will only effect that translation and not any other translations that exist for that node. For example, if you are adding a Global English translation to a campaign and you remove a word in the Call to Action, this word will still exist in the Call to Action for the US English translation. 

*Note: There is one major exception to this rule*: Any changes made to fields that have "(all languages)" next to the field title will persist across _all translations_. For example, if you change the Cause taxonomy while creating a translation, it will change the Cause taxonomy for the campaign itself and every translation it exists in.

![image](https://cloud.githubusercontent.com/assets/6330971/11751364/140163e4-a007-11e5-999b-520ff57303c0.png)

###Editing a translation

###Publishing a translation

###Deleting a translation

All other content on the campaign template that isn't pulled from the fields within the content type are translated via [POEditor](https://poeditor.com) (i.e. The Problem, STEP TWO: PLAN IT, etc.).