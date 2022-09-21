For the Pupper to walk without falling a good calibration is needed.

The calibration tool is located in (A shortcut is found on the Desktop):  

        /home/ubuntu/Robotics/QuadrupedRobot/StanfordQuadruped/

There are 3 buttons:

- Restore: Restore the servos to the factory settings.
- Reset: Read the last saved settings
- Update: Save the current settings

The tool will read and save the data to the EEPROM on the custom PCB connected to the raspberry pi:

        /sys/bus/i2c/devices/3-0050/eeprom

When running run_robot.py, the program will import Config.py located on:

        /home/ubuntu/Robotics/QuadrupedRobot/StanfordQuadruped/pupper/Config.py

Here the EEPROM is read and used as the current configuration when running run_robot.py
![Screenshot from 2022-09-20 20-05-23](https://user-images.githubusercontent.com/111742779/191465223-b7e226f0-762a-463c-a0c2-a7490964629e.png)

