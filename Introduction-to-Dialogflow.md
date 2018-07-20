## Overview
This guide covers introduction to Dialogflow platform & how to build a simple Dialogflow agent, walking you through the most important features of Dialogflow.

## Create your Dialogflow account
### Log in or create a Google account
Dialogflow requires a Google account for log in. If you already have one, skip to the next section. If you don't have a Google account, you can get one here with [your current email](https://accounts.google.com/SignUpWithoutGmail) or [sign up for a Google account and email](https://accounts.google.com/SignUp) at the same time with Gmail.
<br>
<br>
### Create your Dialogflow account
1. Click **Google**

![sign-in-google](https://dialogflow.com/docs/images/getting-started/setup/setup-001.png?dcb_=0.1997793558420733)

2. Allow Dialogflow to access your Google account.
3. Lastly, you'll be taken to Dialogflow's terms of service, which you'll need to accept in order to use Dialogflow.
<br>

## Create your Dialogflow agent
Here we will create an agent completely from scratch, to develop our fully functional chatbot & showcase its development steps. To create a Dialogflow agent:
1. [Log in to Dialogflow](https://console.dialogflow.com/api-client/#/login)
2. Click **Create agent** in the left menu.
3. Enter agent's name, default language, default time zone & then click on **Create** button.

![create-agent](https://dialogflow.com/docs/images/getting-started/first-agent/creating-001.png?dcb_=0.46588382379794324)
<br>

## Dialogflow Console - An Introduction
You should now see the Dialogflow console and the menu panel on the left. The settings button takes you to the current agent's settings.

On the right is the Dialogflow simulator. This lets you try out your agent by speaking or typing messages.

The middle of the page will show the list of intents for the agent. By default, Dialogflow agents start with two intents:
* Your agent matches the **Default Fallback Intent** when it doesn't understand what your users say. 
* The **Default Welcome Intent** greets your users. These can be altered to customise the experience.

![agent-home](https://github.com/gdgbaroda/books2go/blob/wiki/media/images/step05_agent_home.JPG)

### Intents
An intent represents a mapping between what a user says and what action should be taken by your agent. Intent has majorly these sections:
* Training phrases
* Action and parameters
* Responses
* Fulfillment
* Events
* Contexts

### Training
To make sure the agent matches user input as often as possible, it’s important to provide your agent with enough data. The greater the number of natural language examples in the **Training Phrases** section of Intents, the better the classification accuracy. As you and your users chat with your agent, you can access the conversation logs by clicking **Training** in the left menu.

* You can upload sample user inputs by clicking the UPLOAD button in the upper right hand corner.
* You can add more Training Phrases using the POST and PUT API methods for the /intents endpoint.

Click on a dialog listed within the Training tab. Dialogs are named by the first user input in the session and once clicked, it expands to show the entire conversation between your agent and the user.

### History
The History page shows a simplified version of the conversations your agent has engaged in. These logs are chronological and intended to be an overview of how users interact with your agent. The history logs available for agent can be filtered by using the options at the top of the page.

![history](https://dialogflow.com/docs/images/history/history-001.png?dcb_=0.16816532768976056)

You can access all of the logs for an agent by clicking on the **Settings** icon next to the agent's name. On the **General** tab, scroll down to the **LOG SETTINGS** section and click on the **Open logs** link.

When a user said something that wasn't matched to an intent, the interaction will have a yellow warning error icon. Since the History page is used to view the conversations the agent has had with users, you'll need to use one of the following methods to fix the issue:
* Click on the option more_vert icon and click Go to intent. From there, you can add the training phrase to the intent to ensure it will be matched in the future.
* Go to the Training page and fix the **unmatched intent** or **add the phrase to an intent**.

### Analytics
The analytics page gives you insight into how well your agent is performing, so you can work to further improve the user experience you’re providing. Clicking on Analytics in the left hand menu will take you to UI Dashboard. Here you can review statistics relevant to the specific agent.

Two types of data are displayed:
* Usage data: number of sessions and queries per session.
* NLU data: most frequently used intents and exit percentages.

Using the dropdown menu in the upper right hand corner, you can filter the data by chosen date range (1 day, 7 days, or 30 days). 

Sessions This graph represents daily sessions with your agent. One day values are plotted over time, based off 6am UTC timezone. Session flow chart visually summarizes the conversational paths your users have taken when interacting with your agent.

Hover your cursor over the intent names (blue boxes) to see the following information:
* Percentage of all users that matched the intent.
* Number of requests the intent was matched to.
* Percentage of users that exit the intent.
* Clicking an intent expands the next matched intents.

![analytics-session-flow](https://dialogflow.com/docs/images/overview/analytics/analytics-004.png?dcb_=0.12756210419107905)

### Prebuilt Agents
Prebuilt Agents are a collection of agents developed by the Dialogflow team. They are ready to use for user input classification, that is, transforming a user's natural language into actionable data.

In the developer console, you can download agents to your account that fit your use case and use them as a base for building a conversational interface for your app, bot, or device. They are available in multiple languages.

Agent responses are not provided since they either may depend on particular use cases or may need to be retrieved from external sources (from a web service connected to your agent via a webhook or from external APIs or databases connected to your web service). For example, for providing _weather forecast_ for the users, you need to retrieve it from a 3rd party Weather API.

### Small Talk
Dialogflow includes an optional feature called Small Talk, which is used to provide responses to casual conversation. This feature can greatly improve a user's experience when talking to your agent.

In three steps, Small Talk for your existing agent can be enabled:
* In the left menu, click on Small Talk.
* Click on the switch to Enable.
* Click the Save button.