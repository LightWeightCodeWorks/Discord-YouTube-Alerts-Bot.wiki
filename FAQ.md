**This is the current FAQ page. More questions and answers will be added when something significant pops up.**

# Do I need to set up a Discord bot to use this code?
Yes, you need to create a Discord bot by creating an application on the Discord Developer Portal. The code requires the Application ID (to register commands), and a Discord Bot Token. You can read how to create an app here: https://discord.com/developers/docs/quick-start/getting-started

# How does the bot work upon installation?
First, we've simplified the process with Slash Commands, making it very easy to control these alerts. 
- You will add the Channel ID of the Discord Server channel ID that will post updates. (/setchannelalerts) (The bot needs to have permission to view and write messages to the corresponding channel.) 
- Once after, you will provide the YouTube channel link that you'd like to track. (/addchannel) 
- Finally, wait for an upload to appear from that channel! It will be relayed as an alert on your Discord server channel! You can manage channels by entering /listchannels and remove channels with /removechannel.

# How do I find a YouTube Channel ID?
Search for a channel on YouTube, then go to their channel page. Click on their about page or the "More about this channel" tagline. From there, you will see a button on the bottom of their about page called "Share Channel". Click on that, and on the following dropdown, select "Copy Channel ID". You will then have to paste that ID to the /addchannel command so that you can start tracking that user's videos.

<img width="728" height="499" alt="Screenshot 2026-01-12 154243" src="https://github.com/user-attachments/assets/ea35fa7b-31f0-4254-afe6-3d96f38fa4c0" />

# Can we import this repository directly to use with a hosting server?
Yes, you may import this repository straight into a server with the GitHub link, but you will have to make sure that you have created an .env (Environment Variables file) with all of the key details before you start the code with your hosting server. Please make sure your imports do not write any type of activity we find unusual and that are not authorized by our contributors.

# Can you use RSS Feeds besides the API alone?
We will put that into consideration in future versions. We also understand the low costs, benefits and usages of RSS feeds compared to APIs. For now, since we've just started this project up, we are working with the API to optimize and experiment quota limits that are given - before we ultimately decide on transitioning to RSS Feeds in future versions.