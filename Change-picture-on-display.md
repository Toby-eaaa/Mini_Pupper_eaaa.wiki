There is a demo program on the Puppy for showing a picture of a dog:

Path:
/home/ubuntu/Robotics/QuadrupedRobot/Mangdang/Example/display/

Write “ls” to see there is a demo.py program and a dog.png picture.
 
Open the code with sudo nano demo.py
In disp = ST7789() write 27, 24, 26 (specifies connection with display):
 
“Ctrl + o “and Enter for save.
“Ctrl + x “for exit.

Write “sudo python3 demo.py” to run the program and display the demo picture
“Ctrl + c” to stop the demo program (picture will still be there until a new is send to the display).
This demo.py shows the functions to use the display.
