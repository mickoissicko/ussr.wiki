# Installing PKTRIOT

## Archlinux installation
Step 1 **Installing Packetriot to expose the Flask app to your friends (friends..?)**

`$ cd ~/path/to/ussr/directory`

`$ git clone https://aur.archlinux.org/pktriot.git`

`$ cd pktriot`

`$ makepkg -si`

*(ussr-ssl.py)* `$ pktriot http 443` 

*(ussr.py)* `$ pktriot http 80 `

It will ask you for an Email & Password. Head over to [Packetriot](https://packetriot.com/) and make an account, once done, proceed.

**EXAMPLE:**

Email: mickey@koolkids.klan

Password: asirrationalaspi

This will log you in, it may say 'permission denied'. To fix this, run:

`$ sudo pktriot http 443` for ussr-ssl.py
`$ sudo pktriot http 80` for ussr.py

## Windows installation
Step 1 **Installing Packetriot**

Head over to [Packetriot](https://packetriot.com/) and make an account, once done, proceed.

Now that you have an account, go to the [downloads](https://packetriot.com/downloads) page, and scroll down until you find the download for your Window's system's architecture. (32 bit or 64 bit.)

To see the architecture, watch this [tutorial](https://www.youtube.com/watch?v=gHeiQTn0_JU)

After you have downloaded the file, create a new folder in the 2.0 directory, and extract the pktriot.exe there. Open command prompt in an elevated window, and type:

`$ pktriot.exe http 443`

for ussr-ssl.py

`$ pktriot.exe http 80`

for ussr.py

It will ask you for a login, so type in the credentials of the account you created eariler -- and that's it!


