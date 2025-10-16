If you see 
`Warning: no permissions. ADB udev rules missing` and are on linux you can attenpt the below commands and it may help connect.

First off to install adb type in

`sudo apt install adb`
Then create a rule

`sudo nano /etc/udev/rules.d/50-oculus.rules`

`SUBSYSTEM=="usb", ATTR{idVendor}=="2833", ATTR{idProduct}=="0186", MODE="0660" GROUP="plugdev", symlink+="ocuquest%n"`

Reload and re-evaluate udev rules 
`sudo udevadm control --reload-rules`
followed by 
`sudo udevadm trigger`

Kill any running adb servers
`sudo adb kill-server`

Then

`adb start-server`
Respectively 

And finally type in

`adb devices`

You may have to run `adb devices` to restart the device connection on reboot but it should work. If not you can see our discord for possible direct help.

(Previous versions of this guide included running adb under sudio, but this should not be needed)
