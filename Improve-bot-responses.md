The chatbot can work without supervision but it is possible to easily improve the quality of responses by adding new [training phrases](https://cloud.google.com/dialogflow/es/docs/intents-training-phrases) to [intents](https://cloud.google.com/dialogflow/es/docs/intents-overview) and doing a manual review of the bot responses. Dialogflow has two tools to make this task easier: [History](https://cloud.google.com/dialogflow/es/docs/history) and [Training](https://cloud.google.com/dialogflow/es/docs/training). You can find these tools in the menu bar on the left.

<img src="https://docs.google.com/drawings/d/e/2PACX-1vTDEEonsZ3MRdD-M84u8X9MoYR-SAsGL-Gn0YRIylq_1Id7YhG_471agtqA20X8PMoKF01LGYTHT08-/pub?w=1392&h=698" alt="History and Training menu" width="930">

# Adding new training phrases

The training phrases allow the bot to detect what is being requested as well as identify what [parameters](https://cloud.google.com/dialogflow/es/docs/intents-actions-parameters) to look for in the messages. 
To add new training phrases to an intent, its configuration must be accessed from the Intents page.

<img src="https://docs.google.com/drawings/d/e/2PACX-1vT2jXW0rn-gkpNjYUCBKEU6ZIioOMom15tVMWjUthdJQ5YnHD1D3YuB2OeVJKZaWtgHG-U7-n-JLdmv/pub?w=1392&h=698" alt="Intent page" width="930">

When a new training phrase is added, the program will try to identify the parameters that appear in it. If any parameters are not automatically detected, they can be added manually by selecting the desired part of the phrase and choosing the appropriate type in the drop-down menu that will appear.

<img src="https://docs.google.com/drawings/d/e/2PACX-1vSKufFuRePX7MGyXb6u61ChCvHTj_Yqre7C32KDLfBRgSYsKUlPZgim57QR66OhURmY0CvGPkYqp5Ch/pub?w=1392&h=698" alt="Training phrases" width="930">

# History

You can find the most recent conversations on this screen. Clicking on each of them you can get more details of the messages.
It is normal that most of the agent's responses are not directly transcribed. This is because these responses are not generated directly by Dialogflow. To access the detailed information of the response, click on the menu marked in the image and select the option Raw interaction log.

<img src="https://docs.google.com/drawings/d/e/2PACX-1vTXSyq37zJh-2QBgpJsUSUKFl3CqiKCPn8FTzwAsrxVKgF0ERPcJeVtL321TSbjulqyxdUckFU7pVSW/pub?w=1392&h=698" alt="History" width="930">

In the fulfillmentMessages section you can find the different components of the responses, mainly texts and buttons, although other types of [rich response messages](https://cloud.google.com/dialogflow/es/docs/integrations/dialogflow-messenger#rich) could be included.

<img src="https://docs.google.com/drawings/d/e/2PACX-1vSOnJZkjdgyjRZZl9-YPs-G8sH1rDpWPFt9xLJWYbw-FlhssUiDfPuecyL1aI1tcGvsEbqIZBqPWUpM/pub?w=761&h=698" alt="Log" width="550">

# Training

This page is similar to the history page but allows some additional actions. Selecting a conversation opens a menu like the one in the figure. 

<img src="https://docs.google.com/drawings/d/e/2PACX-1vShUNT1uuxdEEyLSVet52JZgi8bSXypwRw3qYYTM_dsn9wDmE0fHbQCBqJTjB2YCp0hWEqtTlJCzsZC/pub?w=1349&h=685" alt="Log" width="550">

In this menu you can find two types of tools:

* The intent that the program has matched with each phrase is shown after it. If an error has occurred, you can manually match the phrase with the appropriate intent to improve interaction with future users.
* On the right you can find a menu with three buttons: one to save the current phrase as a training phrase for the matched intent, another to add it to the phrases of the Default fallback intent and another to remove the interaction from the history

