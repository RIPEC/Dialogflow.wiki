On this page you can find information on how to modify the user data sheets for the RIPEC bot. The user data sheets contain the information that users will request from the bot. The information on these sheets should be modified by the staff of the different universities participating in the project.

The sheets that fall into this category are:

* Embassies
* ServiceData

To facilitate the task of filling in the table, the columns of the different sheets have been divided into three large groups by marking the background of the header row with a different color. In this way we have:

* Red: mandatory information.
* Green: mandatory information. Only options from the drop-down menu can be selected.
* Gray: optional information. The data in some of these columns also require specific formatting.

The formatting of the data in the columns of each sheet will be detailed below. It is important to respect the format of the data entered in each column, otherwise operating errors may occur. It is also recommendable to test that the information entered is displayed correctly by asking for it in the bot chat.

# Embassies

The columns of this sheet should be in the following format:

|Column name	|Format		|Data|
|--|--|--|
|origin*	|Country	|Country of origin of embassy|
|country*	|Country	|Country where the embassy is located|
|city		|Text		|City where the embassy is located|
|type		|Text		|Embassy or consulate|
|web		|Web address	|Embassy website|
|email		|Text		|Embassy contact email|
|phone		|Text		|Embassy contact telephone number|
|hours		|Text		|Embassy hours|
|address	|Text		|Embassy address|

\* Mandatory information

# ServiceData

The columns of this sheet should be in the following format:

|Column name		|Format		|Data|
|--|--|--|
|universityId*		|University	|University to which the service belongs|
|serviceId*		|Service	|Type of service|
|web			|Web address	|Service website|
|email			|Text		|Service contact email|
|phone			|Text		|Service contact telephone number|
|hours			|Text		|Service hours|
|address		|Text		|Service address|
|description		|Text		|Text that will appear in the bot answer at the end of the sentence: “This is the information I have about...”|
|otherInformation	|Text		|Other relevant information. This column is not used in the bot programming and only serves to inform the people in charge of including new data about the services.|

\* Mandatory information