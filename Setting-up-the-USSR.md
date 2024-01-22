# Setting up the USSR for your PC

## Archlinux installation
This guide assumes you have basic Archlinux & overall Linux experience. Please fix the issue yourself if you encounter any.

 **Let's install Python & dependencies**

`$ sudo pacman -S python`

`$ cd ussr-xyz`

> ussr-***xyz*** is the version, e.g. you are using version 2.2, that would be: ussr-2.2

`$ cd archlinux`

`$ chmod +x install.sh`

`$ ./install.sh`

**Running the USSR**

`$ cd server-arch`

`$ sudo python ussr(-ssl).py`

> ussr-ssl.py is optional, use the SSL version if you want HTTPS instead of HTTP. It doesn't matter if you will use Pktriot, though.
