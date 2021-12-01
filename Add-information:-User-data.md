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

The columns of this sheet must be in the following format:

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

The columns of this sheet must be in the following format:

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

# Example

In this section you can see an example of how to add a new row to the service data table. The procedure for adding a new row to the embassy table is similar.

As indicated above, columns with a green header cell background must be filled in by selecting one of the possible values from the drop-down menu. To do this, click on the arrow button on the right side of the cell and select the desired value.

<img src="https://docs.google.com/drawings/d/e/2PACX-1vT_XNLNuc3tXFY_c5RHfhBqFI6UlBvn_iZ-5ki9od6xVjaFUgXpP4veAUJKeMnqb5l4WdvtVgtxOAje/pub?w=1475&h=340" alt="DropDown menu">

The other columns are optional, but the more information the table has, the more useful the answers the bot will be able to give to users. Also remember that the web column can only contain a link to the service's website without any other information.

## Tips and tricks

* You can add more than one line in each cell by pressing the key combination `Ctrl+Enter`. Line breaks will be retained in the bot's responses helping to make the text more readable.

<img src="https://docs.google.com/drawings/d/e/2PACX-1vTCYGevSW3yzHCA-3hk2Y6fsNjfo_QKnCg1dRL5VS8mnfdOMnqTHjR3_jCT9h5zKOk--WuRzawFl-8Q/pub?w=1243&h=717" alt="More lines" width="930">

* You can customise the response and the button (if any) by adding a description to the service. If you leave the cell empty, the default texts will be used.

<img src="https://docs.google.com/drawings/d/e/2PACX-1vTVFn_-r1bdD4zlz462I-j63Z7MFYDMM_1uiL74EwB9ySDwrBfSMrKlhOcGDsDOisc9Qlmq0Mc7gTex/pub?w=1579&h=717" alt="Description" width="1200">

* If you copy and paste content from other documents into the table, use the paste values only option from the context menu (right click > paste special > values only). You can also use the keyboard shortcut `Ctrl+Shift+V`. This is not mandatory but helps system maintenance.

<img src="https://docs.google.com/drawings/d/e/2PACX-1vSNihfnhYXSzIJWqRMGcJ0HuF7k9EaV0otOA0b6d9yDcuIkAHEF2MYkgDaVK2bIl6VFfMeKb3FRPoY-/pub?w=1307&h=716" alt="Paste values" width="1030">
