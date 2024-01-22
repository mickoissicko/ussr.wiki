# Setting up the USSR for your PC

## Archlinux installation
This guide assumes you have basic Archlinux & overall Linux experience. Please fix the issue yourself if you encounter any.

Step 1 **Let's install Python & dependencies**

`$ sudo pacman -S python`

`$ cd ussr-xyz`

> ussr-***xyz*** is the version, e.g. you are using version 2.2, that would be: ussr-2.2

`$ cd archlinux`

`$ chmod +x install.sh`

`$ ./install.sh`

Step 2 **Running the USSR**

`$ cd server-arch`

`$ sudo python ussr(-ssl).py`

> ussr-ssl.py is optional, use the SSL version if you want HTTPS instead of HTTP. It doesn't matter if you will use Pktriot, though.

## Windows installation
Step 1 **Python**

Download [Python 3.9.10](https://www.python.org/downloads/)

Run the installer, disable PATH limit, and add Python to PATH, it should be in the installer options; if it is not, refer to this [tutorial](https://www.youtube.com/watch?v=Y2q_b4ugPWk)

Step 2 **Dependencies**
Open an elevated command prompt window in the ussr directory.

`$ cd ussr-xyz`

> no need for this if you are already in the directory

> not explaining what 'xyz' is, scroll up

`$ cd windows`

`$ "install.bat"`

