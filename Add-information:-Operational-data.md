On this page you can find information on how to modify the operation data sheets for the RIPEC bot. The operational data sheets contain general information about the different types of responses that the bot is capable of producing. These sheets should be modified exclusively by the person in charge of maintaining the bot (in collaboration with a member of the university concerned), since these modifications must be accompanied by changes in its programming.

The sheets that fall into this category are:

* Countries
* Universities
* Services

To facilitate the task of filling in the table, the columns of the different sheets have been divided into three large groups by marking the background of the header row with a different color. In this way we have:

* Red: mandatory information.
* Green: mandatory information. Only options from the drop-down menu can be selected.
* Gray: optional information. The data in some of these columns also require specific formatting.

The formatting of the data in the columns of each sheet will be detailed below. Likewise, the changes that must be made both in Dialogflow and in the program for the changes to take effect will be explained.

# Countries

The columns of this sheet must be in the following format:

|Column name		|Format		|Data|
|--|--|--|
|id*			|Text		|Country name|
|synonyms		|Text		|Alternative country names (colloquial name, acronym...)|
|demonym*		|Text		|The name of the inhabitants of the country|
|embassyWeb		|Web address	|Website with information about the country's embassies and consulates abroad.|
|healthMinistryWeb	|Web address	|Website of the country's health ministry|
|foreignMinistryWeb	|Web address	|Website of the country's foreign ministry

\* Mandatory information

## Edit entities

Entities are data that Dialogflow looks for in the users' messages. This data is then used to elaborate the answers provided by the bot. This is why, each time new information is included in this sheet, it is necessary to add the same information to the Dialogflow entities.

The entities tab is located on the left menu in the Dialogflow control console. Add a new row and fill in the fields. The reference value must exactly match the data in the id column in the spreadsheet. In this case, we have also included the demonym in the synonyms section so that the bot can directly recognize the country of origin in phrases such as "I am Italian". 

<img src="https://docs.google.com/drawings/d/e/2PACX-1vRXLi8VqW2m7Wd1fZh-hRKMen7BvO7vB8GReV1tAwYgGzjlFSG139dGyonDZOpxdCo0lRzwH7wAYhrv/pub?w=1443&h=702" alt="Entities menu" width="930">

# Universities
The columns of this sheet must be in the following format:

|Column name	|Format		|Data|
|--|--|--|
|id*		|Text		|University identifier (preferably an acronym)|
|synonyms	|Text		|Alternative university names (full name, colloquial name, other acronym...)|
|country*	|Country	|Country where the university is located|

\* Mandatory information

## Edit entities

The content of this sheet must be added to the Dialogflow entities in the same way as described in the previous section.

# Services

The columns of this sheet must be in the following format:

|Column name			|Format		|Data|
|--|--|--|
|id*				|Text		|Type of service|
|service			|Text		|Explanation of the service. This column is not used in the bot programming and only serves to inform the people in charge of including new data about the services.|
|buttonDefaultDescription	|Text		|Text of the link button to the website of the requested service|
|buttonIcon			|Icon name	|Button icon. Selected from the [Material design icons web](https://fonts.google.com/icons). Default: chevron_right|
|description*			|Text		|Text that will appear in the bot answer at the end of the sentence: “This is the information I have about...”|

\* Mandatory information

In the following image you can see the result of editing the fields of the different columns:

<img src="https://docs.google.com/drawings/d/e/2PACX-1vSWeiCvzzExE5OKeiR4piSegbtfdMge0TZuI2l9PagH6da3Lrtos5nNmpL59KkTOXFmRzfvc66vKFZO/pub?w=1825&h=655" alt="Service chat example" width="930">

## Add services

Adding new services is considerably more complicated than adding new countries or universities. To do this correctly it is necessary to create a new intent in Dialogflow and add it to the program. You can find the detailed process on this [[page|Create-new-service]].
