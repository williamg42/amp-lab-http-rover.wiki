# Power On!

Turn on the Omega using the switch.

# Wait till it boots

The amber LED on your Omega should turn on and then start blinking after about 10 seconds. In about a minute, the LED will stop blinking and remain solid, this means that the Omega has completed its boot sequence!

It’s possible that your Omega will behave a little differently: if the amber LED on your Omega turns on and remains on, wait for about a minute, and your Omega will have booted.

Congrats, your omega is not ready to be programmed!

# Using the Setup Wizard

## Some Computer Configuration

Your computer may need some additional programs to access the Omega through a browser:

If you are using Windows, install Apple’s Bonjour Service 
If you are using OS X, you’re all set to go
If you are using Linux, the Zeroconf services should already be installed and you will be good to go

## The Omega’s Name

Let’s find your Omega’s name before going any further.

There’s a sticker on the Omega’s shielding, the text printed here is the Omega’s unique MAC address, we’re interested in the last four digits that are in bold. 
Your Omega’s name is Omega-ABCD where ABCD are the last four digits from the sticker.



# Connect to the Omega’s WiFi Network

The Omega hosts it’s own WiFi network access point. Lets connect your computer to it. The WiFi network is named the same as your Omega and the default password is 12345678

# The Setup Wizard

Open your favourite browser and navigate to http://omega-ABCD.local/ where ABCD are the same characters from the network name above. If the page doesn’t load, you can also browse to http://192.168.3.1


Login with the Omega’s default credentials:

username: root
password: onioneer
Setup Wizard Login

After you’ve logged in you’ll be asked to connect to a Wireless Network. This is MANDATORY in order to complete the Setup Wizard.

## Setup Wizard wifi configure

Enter your Wireless Network information and click Configure. Your Omega will attempt to connect to the network. This can take up to a minute to complete.

The Omega’s AP will go down and not be accessible during this process, sit tight, it’ll come back up when the configuration is done!

After a minute, check the wifi you are connected to. If you are not connected to your omega's wifi network, please select and reconnect to it.

Once connected, you will be moved to the next step.

On this step you can choose to register your device on the cloud. Click Skip Step to move onto the next step.

You’ve nearly finished now. Click the Upgrade Firmware and Install Console button to do just that. This will upgrade your Omega to the latest firmware and install the Console for you.

Your Omega will download the latest firmware, and then begin installing it. This process takes several minutes, sometimes more depending on your Internet connection.


At the end of the installation process, the Omega will automatically reboot. It will be ready for use when the Omega’s LED stops flashing and remains solid.

Some Omega2+ models may not reboot automatically. If you reach the page pictured above and your Omega2+’s LED turns off and remains off for longer than about 15 seconds, you will need to manually reboot your Omega. 
Either toggle the power switch on your Dock or disconnect the power briefly and reconnect it, and your Omega2+ will reboot and complete the upgrade. It will be ready for use when the LED stops flashing and remains solid.

All Done!

# Download the repository

wget --no-check-certificate https://github.com/williamg42/amp-lab-http-rover/archive/master.tar.gz
tar -xvzf master.tar.gz
Navigate into the directory
cd amp-lab-http-rover-master
Run the install script
sh ./install.sh
start the webserver:
sh ./run_server.sh
The server also automatically starts on boot

Usage
Connect to Wifi:

Connect to omega's wifi: OMEGA-XXXX with password 12345678
Open a web browser

On a Chrome:

go to www.rovercontrol.io:8000
On anything else:

go to www.rovercontrol.io
If the web page loads, you are good to go!

Please create an Issue on this repository if you encounter any issues.