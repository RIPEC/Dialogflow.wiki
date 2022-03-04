One of the main functions of the bot is to provide information about the most important services provided by the different universities. To add a new service you must follow these steps:

1. Add the information about the new service to the Services sheet of the spreadsheet
1. Add the new service to the script associated with the spreadsheet
1. Create a new intent in Dialogflow that recognizes when someone requests information about the service.

Once all these steps have been completed, the staff of the different universities should fill in the corresponding data in the ServiceData sheet, as explained on the page dedicated to [[user data|Add-information:-User-data#servicedata]].

# Add services to spreadsheet

To add a new service to the spreadsheet, a new row must be filled in the Services sheet. The columns of this sheet must be in the following format:

|Column name			|Format		|Data|
|--|--|--|
|id*				|Text		|Type of service|
|service			|Text		|Explanation of the service. This column is not used in the bot programming and only serves to inform the people in charge of including new data about the services.|
|buttonDefaultDescription	|Text		|Text of the link button to the website of the requested service|
|buttonIcon			|Icon name	|Button icon. Selected from the [Material design icons web](https://fonts.google.com/icons). Default: chevron_right|
|description*			|Text		|Text that will appear in the bot answer at the end of the sentence: “This is the information I have about...”|

\* Mandatory information

# Edit the script

The script associated with the spreadsheet is responsible for selecting and returning to dialogflow the answer created from the information of the different sheets and the data provided by the chat user. The main problem with this system is that the data reads from the table are relatively slow. To reduce them as much as possible, new services must now be added manually to the program code. 

The code editor can be accessed from the Extensions menu.

<img src="https://docs.google.com/drawings/d/e/2PACX-1vQRTdtCcg5e8uvjfbPHTLWyyWTD5PYGfDrY22zd7ZElz1u5EQdOb052G34VI5VptJuyid8FPL8HqrQv/pub?w=1203&h=444" alt="Script menu" width="700">

You must add the id of the new service to the variable called _universityIntentNames_. 

After that, you must save everything either by using a keyboard shortcut (`Ctrl+S` in Windows) or by clicking on the icon in the toolbar. A yellow dot next to a file name in the left menu indicates that the file has not been saved after you have made any changes. Make sure everything is saved before proceeding to deploy the new version of the program.

<img src="https://docs.google.com/drawings/d/e/2PACX-1vR3LN-SNNkJSD-Wz-Fi1k189-fg3iRAWBMubMCce84HiTIkba8BXGLv9tlP9YPkLBF48BBzPjfdfad2/pub?w=1548&h=340" alt="Edit and save">

To deploy the current version select Manage deployments from the menu in the upper right corner of the editor. Click on edit (the pencil icon) and then select New version from the Version drop-down menu. Optionally you can add a description. To finish, click on the Deploy button in the lower right corner of the screen.

<img src="https://docs.google.com/drawings/d/e/2PACX-1vSUykgPlxyIAaHlxdnKGWyxp3etrgFfOVHtjtHbk0kB-Y_HzP5G0EIHJixLq1CcoXV510BciukZHa5y/pub?w=1548&h=680" alt="Deploy">

Normally, the previous step would be the last one you need to do before creating a new Intent in Dialogflow. However, if for some reason you need to create a new implementation instead of editing an existing one, you must copy the URL of the Web App and paste it into the Dialogflow Fulfillment screen as shown in the image.

<img src="https://docs.google.com/drawings/d/e/2PACX-1vTLe1xKeAPuUQrlr5WOh7Sv1I3V-o8rakGa3VQXmXx0Yuu5ezYbii4sAz-jS1kCWGHZXXuUHeeyfRA_/pub?w=1443&h=702" alt="Fulfillment" width="930">

# Create a new Intent

Creating a new Intent in Dialogflow is not difficult, but you must follow these instructions to the letter so that the program can communicate with the database correctly.

To create a new intent click on the plus symbol in the left menu of the Dialogflow page or click on the Create Intent button in the Intents tab.

<img src="https://docs.google.com/drawings/d/e/2PACX-1vTd6--3c0UFJDd4pdMUu4_78u5-JhWOCQZYizZL2DZEi59KJk3UJ-knASt3C4IscJwOcPU6N_L8VsPj/pub?w=1439&h=339" alt="New intent" width="930">

The name of the new Intent must match exactly (including uppercase letters, lowercase letters and spaces) with the id written in the database and in the script

<img src="https://docs.google.com/drawings/d/e/2PACX-1vSglKMQY8b7LXyGdb9asDLeL2Od5w9NPTq7LruaNUFlHLmpWC0j3iO8-r7W85OlgbEl9KwIjWNjH35N/pub?w=1551&h=591" alt="Intent name">

The next thing to do is to add training phrases. Add all the phrases you think a user might use to ask about the new service you are adding. Dialogflow is able to recognize phrases that do not match exactly so it is better to add a few very different phrases rather than many very similar ones.

It is recommended that in some of the sentences you also include the name of a university and some specific information that the user may request about the new service. The data that may be available for each service are:

* Web
* Email
* Phone
* Address
* Hours

When a new training phrase is added, the program will try to identify the parameters that appear in it. If any parameters are not automatically detected, they can be added manually by selecting the desired part of the phrase and choosing the appropriate type in the drop-down menu that will appear.

<img src="https://docs.google.com/drawings/d/e/2PACX-1vSKufFuRePX7MGyXb6u61ChCvHTj_Yqre7C32KDLfBRgSYsKUlPZgim57QR66OhURmY0CvGPkYqp5Ch/pub?w=1392&h=698" alt="Training phrases" width="930">

Two parameters should appear in the Action and parameters section. The data for these parameters are as follows:
|Required	|Parameter name		|Entity			|Value			|Is list|
|--|--|--|--|--|
|No		|universities		|@universities		|$universities		|No|
|No		|requiredInformation	|@requiredInformation	|$requiredInformation	|No|

It is very important that the names of the parameters are exactly those in the table above, respecting upper and lower case.

Additionally, you have to assign a default value to the parameters. To do this, select Default value from the menu that appears when you mouse over the right side of the parameter table. Type the word default, all lowercase, in the configuration window and close it. Remember to assign the same value to both parameters.

<img src="https://docs.google.com/drawings/d/e/2PACX-1vQMInXMbNyg0KRVm3lJmmyVyAPNBb7SZvC1ELJ5v4xwCgGXWQ0sEUY4acqrq1MAAYbOFU_5o6oAc0aL/pub?w=1445&h=809" alt="Default value" width="930">

Finally, you must check the option to enable webhook calls for this intent in the Fulfillment section at the bottom of the page.

<img src="https://docs.google.com/drawings/d/e/2PACX-1vQQEy96J8epAazL1m5LXT-UN9SFCc0ilWSTKY4rxVVuPoIYKJeVum3u8qPNrC2BDb-TPHsiMZeE-fHS/pub?w=1395&h=286" alt="Fulfillment" width="800">

