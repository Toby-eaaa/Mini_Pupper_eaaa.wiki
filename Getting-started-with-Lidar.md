The Lidar is used to measure the distance and angle of the surroundings of the Pupper.

The Lidar used in this example is the Okdo Lidar hat. 
It uses a low-powered infrared laser beam at 360 degrees.
A Serial Adapter Module is used to connect the Lidar to the Raspberry Pi's USB port.
![20220923_091702](https://user-images.githubusercontent.com/111742779/191909816-f4c7ab21-381d-4599-923a-afbdaad7df6f.jpg)

For the Raspberry Pi to be able to get data from the USB port, brltty need
![Screenshot from 2022-09-23 15-29-13](https://user-images.githubusercontent.com/111742779/191911640-375bf73e-9d00-485c-abae-1ff6e4e6b7d5.png)
s to be removed.
"BRLTTY is a background process (daemon) which provides access to the Linux/Unix console (when in text mode) for a blind person using a refreshable braille display"
Remove it:

    sudo apt-get remove brltty

To find the connected Serial port use grep:

    sudo dmesg | grep tty

Here it is "ttyUSB0":
![Screenshot from 2022-09-23 15-29-13](https://user-images.githubusercontent.com/111742779/191911655-30a881c0-6969-4059-a8a8-2aaf479db003.png)
