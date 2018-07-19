This guide covers Dialogflow agent settings. Clicking on the gear icon to the top left corner of the page navigates to agent settings. There are total five tabs on the settings page as below:

### General
* Name of the agent, description, default time zone & avatar for the agent is available to customize.
* Default language is shown.
* When the agent is setup, a new **Google Project** is created & Project ID is defined.
* corresponding **Client access token** & **Developer access token** are generated and available below Google Project ID which are not supposed to be shared with anyone.
* To delete the agent, **DELETE THIS AGENT** is used provided inside **DANGER ZONE** box.

![settings-home](https://github.com/gdgbaroda/books2go/blob/wiki/media/images/step06_setup_agent.JPG)

### Languages
* Additional languages are available to choose, but the default language is not changable once defined while creating the agent.
* Developer needs to explicitly specify user expressions & other parameters for additional languages separately.

### ML Settings
* Core technology which powers the agent.
* The agent uses natural language processing (NLP) to understand what the user says, extract info and trigger proper invocations.
* All of this is possible via under the hood ML algorithms which can be tweaked a little bit.
* Generated ML model is specific to the agent.
* Developer can choose between 
  * **Hybrid mode**: Used when less number of user expressions are available (building chatbot from the scratch)
  * **ML Only mode**: Used when large number of user expressions & conversations are available (when chatbot is in production since long time & have learnt a huge number of different scenarios from user interaction)
* ML Classified Threshold is the score of how much the model is confident, beyond which, the input will be matched. The higher the number, the more precise input needs to be given.

![settings-ml](https://github.com/gdgbaroda/books2go/blob/wiki/media/images/step07.1_ml_setup.JPG)

### Export and Import
* To train an agent from the gathered data from outside or from another agent, **IMPORT FROM ZIP** helps.
* To provide current agent's data to another agent, **EXPORT AS ZIP** is used, the zip is then imported into another agent.
* To restore the same agent's data, developer can use a previous version of exported zip with **RESTORE FROM ZIP**.

### Share
* To share the agent with more than one developer who can work as a team, inviting them with desired privilages & saving does the work.