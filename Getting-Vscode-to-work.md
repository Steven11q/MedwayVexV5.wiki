Vex stopped officially supporting most other programs, and I just like Vscode, so I decided to embark on a journey to get the Vex Vscode plugin to run on linux. 

At the time of writing this guide was written for Manjaro linux, now tuxedo. 

After installing Vscode and the plugin I couldn't get the brain to connect. To fix this I had to create a file "/etc/udev/rules.d/50-myusb.rules" containing the following udev rules:

`KERNEL=="ttyUSB[0-9]*",MODE="0666"`
`KERNEL=="ttyACM[0-9]*",MODE="0666"`
After, I then ran:
'sudo usermod -a -G dialout $USER'

After that I could connect the brain but I couldent get c++ code to properly compile so I had to install 
ncurses5-compat-libs (check the debug because it will be probably be different for you)
May or may not be necessary but I also made links for ncurses
ln -s /usr/lib/libncursesw.so.6 /usr/lib/libtinfo.so.5
sudo link /lib/libncursesw.so.6.2 /lib/libncurses.so.5


If your using Vscode I highly encourage you to run 'git clone https://github.com/Steven11q/MedwayVexV5' to clone this repository and use the built in git features in vscode to update the codebase as you work. For more info see the Git section