# set up PI image
## image raspian lite buster image on sd card
## add empty ssh file to sd card so ssh will be enabled
## add wpa_supplicant.conf to sd card with info for your wifi
Put in your wifi info:
> ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
> update_config=1
> country=US
> network={
> 	ssid="YOUR NETWORK HERE"
> 	psk="YOUR PASS HERE"
> 	key_mgmt=WPA-PSK
> }

## load sd card
# Start up the raspberry pi
## ssh in with pi as user and raspberry as password or plug in to TV with HDMI for initial setup and use a usb keyboard
## update apt-get
>sudo apt-get update

## upgrade libraries
>sudo apt-get upgrade

## Configure raspberry pi
>sudo raspi-config
in network:
>set your hostname (don't reboot yet)
>set your wifi information if you didn't do it on the SD card when you started
in localization:
>set wifi country
>change keyboard layout to your country.  I'm in US and use 104 key(if you change this, do it before you change the password)
>change to your correct timezone
>Change your locale (if in US, unselect en.gb and select en.US UTF8
Then finish and select Reboot
If you have no option to reboot
>sudo reboot

# Change the password
This time log in and change the password from the command line
passwd
or by using the raspi-config option.

#install git
>sudo apt-get install git

#clone the webcontrol code
>git clone https://github.com/madgrizzle/WebControl.git

set python 3 as the default version
>sudo update-alternatives --install /usr/bin/python python /usr/bin/python3.7 1
>python --version
 (should show python 3.7.3 rather than 2.7.16)

#install the required libraries
## install pip for python3
>sudo apt-get install python3-pip

## install openCV4 (like [here](https://www.pyimagesearch.com/2019/09/16/install-opencv-4-on-raspberry-pi-4-and-raspbian-buster/))
>sudo apt-get install build-essential cmake pkg-config
>sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev
>sudo apt-get install libxvidcore-dev libx264-dev
>sudo apt-get install libfontconfig1-dev libcairo2-dev
>sudo apt-get install libgdk-pixbuf2.0-dev libpango1.0-dev
>sudo apt-get install libgtk2.0-dev libgtk-3-dev
>sudo apt-get install libatlas-base-dev gfortran
>sudo apt-get install libhdf5-dev libhdf5-serial-dev libhdf5-103
>sudo apt-get install libqtgui4 libqtwebkit4 libqt4-test python3-pyqt5
>sudo apt-get install python3-dev
>wget https://bootstrap.pypa.io/get-pip.py
>sudo python get-pip.py
>sudo python3 get-pip.py
>sudo rm -rf ~/.cache/pip

### edit bash rc
>nano ~/.bashrc
put these lines at the end:
'# virtualenv and virtualenvwrapper
export WORKON_HOME=$HOME/.virtualenvs
export VIRTUALENVWRAPPER_PYTHON=/usr/bin/python3
source /usr/local/bin/virtualenvwrapper.sh

>source ~/.bashrc
>pip install opencv-contrib-python==4.1.0.25

## install WebControl requirements
>cd WebControl
>sudo pip3 install -r requirements.txt

##install cwiid (if you want to do wii controller work)
$ git clone https://github.com/azzra/python3-wiimote.git
$ aclocal
$ autoconf
$ ./configure
$ make
$ sudo make install

# OPTIONAL install samba file sharing
One other item if working with a raspberry pi (rpi) that makes my life easier is enabling the samba server so you can copy your gcode files over or work on the rpi code in visual studio code and have the code saved directly on the rpi.

$ sudo apt-get install samba samba-common-bin
$ sudo nano /etc/samba/smb.conf

set mask to 775 or 777 for items in there

> [global]
> netbios name = MaslowPi
> server string = Maslow File Drop
> workgroup = WORKGROUP

> [MASLOW]
> path = /home/pi/
> comment = No comment
> writeable=Yes
> create mask=0777
> directory mask=0777
> public=yes

> [GCODE]
> path = /home/pi/.WebControl/gcode
> comment = No comment
> writeable=Yes
> create mask=0777
> directory mask=0777
> public=yes

$ sudo smbpasswd -a pi
$ sudo service smbd restart