# Port-forwarding your Minecraft server
We will be using ngrok because it is better.

# Installation for Archlinux
Step 1 **Installing ngrok**

Step 1a **Install snap**

`$ cd ~/`

`$ git clone https://aur.archlinux.org/snapd.git`

`$ cd snapd`

`$ makepkg -si`

Step 1b **Install ngrok**

`$ sudo snap install ngrok`

Step 2 **Making an account and logging in**

Make an account on the [ngrok](https://dashboard.ngrok.com/signup) website.

After you have made the account, navigate to the [setup](https://dashboard.ngrok.com/get-started/setup/linux) page

`$ ngrok config add-authtoken THE-AUTHTOKEN-GIVEN`

Change 'the-authtoken-given' to the one given on the website.

Step 3 **Starting Ngrok**
You do not need to start ngrok manually, `ussr(-ssl).py` does it automatically for you, unless you have ngrok.functionality=False.

Step 4 **Running the tool**
Copy the webhook URL

![](https://i.ibb.co/0Qb8d4q/Untitled.png)

Navigate to Line 26, and edit this:

`discord_webhook_url = "ur_webhook_noob"`

with the actual webhook URI.

![](https://i.ibb.co/wyTZ0nH/2.png)

After you have added the URL, run the following command in the directory where `ngroksenpai.py` is located.

`$ sudo python ngroksenpai.py`

Enter your password and it should send the links in Discord!

# Installation for Windows
Step 1. **Installing Ngrok**

Install [ngrok](ngrok.com). You can choose the [64-bit version](https://bin.equinox.io/c/bNyj1mQVY4c/ngrok-v3-stable-windows-amd64.zip) or the [32-bit version](https://bin.equinox.io/c/bNyj1mQVY4c/ngrok-v3-stable-windows-386.zip). 

Step 2 **Making an account and logging in**

Make an account on the [ngrok](https://dashboard.ngrok.com/signup) website.

After you have made the account, navigate to the [setup](https://dashboard.ngrok.com/get-started/setup/linux) page

Open a command prompt window in the folder where you downloaded ngrok, and type

`$ ngrok.exe config add-authtoken THE-AUTHTOKEN-GIVEN`

Step 3 **Starting the service**

You do not need to start ngrok manually, `ussr(-ssl).py` does it automatically for you, unless you have ngrok.functionality=False.

Step 4 **Running the tool**
Copy the webhook URL

![](https://i.ibb.co/0Qb8d4q/Untitled.png)

Navigate to Line 26, and edit this:

`discord_webhook_url = "ur_webhook_noob"`

with the actual webhook URI.

![](https://i.ibb.co/wyTZ0nH/2.png)