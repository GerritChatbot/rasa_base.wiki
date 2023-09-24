https://stackoverflow.com/questions/61432970/how-can-i-send-a-message-to-botfather-programmatically

It is much more fun (and sometimes straight up necessary) to see whatever you are working on directly in the GUI of Telegram for example. Some elements are not visible in terminal and you just need to see it in the real front-end.

Since we are using only one front-end for the moment: Telegram, here is a tutorial how to do just that.

# Register to telegram
This usually only requires you to use your phone number, similarly to Whatsapp. Desktop and mobile version are both ok.
https://telegram.org/

# Get API hash and pswd
Once you have an account, go to [this page](https://my.telegram.org/auth?to=apps) to get credentials to use Telegram programatically - it will come in play in a later step. 

You need to insert your phone number and confirm within Telegram app.
Then you will go through something similar as shown in [this article](https://dev.to/vadimkolobanov/telegram-parsing-part-1-setup-and-first-launch-1j2m) - only the first two boxes are required and dont really matter that much. After you confirm, you will see API hash and API id field. You will need them in the next step.

# Use script to generate bot
Go to your terminal inside the Gerrit project. In the "scripts" folder, there is a python file called "telethon_bot_creation.py". Run this script - within the terminal, you will be asked to insert the API hash and API id field. NOTE: when you copy the values into the terminal, do not use CTRL+V, but just right click. You will not see any values being inserted, but they were. When you confirm, do the same for the second value. If it fails, just try again, usually the pasting of the values is the problem.

Eventually you will see within your Telegram app that BotFather created a bot for you. This bot has its own name and API token. These are the values we need and what we have been trying to get the whole time.

# Edit credentials
With your bot created, you just need to follow [this tutorial](https://amilrubasinghe.medium.com/rasa-chatbot-connects-with-your-telegram-account-e2e61f4264d4). The channel will be the custom telegram channel, please within the url key (the part before webhook) is not going to be telegram, but custom_telegram. Also note that the values are inserted as strings, so within "".

For ngrok, be sure to use `ngrok http 5005`. Ngrok can be downloaded [here](https://ngrok.com/download).

What will now happen is, that when you run a rasa server, it will connect to the bot you have set up in the credentials, via ngrok. You have run a rasa server on your local device and when you chat with the created bot, it will respond using whatever model you have created for it. Perfect for testing!