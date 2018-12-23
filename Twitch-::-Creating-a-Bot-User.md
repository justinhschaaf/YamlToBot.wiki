## Creating a Bot User

To get started with YamlToBot, you must first create a new Twitch account dedicated to your bot.

### Step 1

First, you must sign up for a new Twitch account. Go to the Twitch homepage and [create a new account](https://www.twitch.tv/signup) for your bot.

![Twitch Signup](https://i.imgur.com/pzhaGd4.png)

### Step 2

Go to the [Twitch Developer Dashboard](https://glass.twitch.tv/console/apps/create) and register a new app. 

![Twitch Developer Dashboard](https://i.imgur.com/Wu9MSTb.png)

Give it a name, give it an OAuth Redirect URL of ```http://127.0.0.1:7090/oauth_authorize_twitch```, and set the category to Chat Bot. Then press the "Create" button.

![Register a new Application](https://i.imgur.com/1c07kCK.png)

### Step 3

You should have been taken back to the [Twitch Developer Applications Dashboard](https://glass.twitch.tv/console/apps). Press the "Manage" button by your new application.

![Twitch Developer Application Dashboard](https://i.imgur.com/dUSY3j6.png)

Create a new client secret by pressing the "New Secret" button near the bottom of the page. Write this down, along with your Client ID, in a secure location. Your client secret will not be shown again.

![Twitch Client Secret](https://i.imgur.com/m3XH1vr.png)

### Step 4

Go to [this url](http://twitchapps.com/tmi/) to get your bot client's OAuth token. Press the "Connect to Twitch button on the main page. After that, your token should be shown on the screen. Write this down along with your client secret and your client id.

![OAuth Token Generator](https://i.imgur.com/R3nF4Ar.png)
