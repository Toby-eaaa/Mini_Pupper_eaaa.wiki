The sequencer will imitate the joystick (joystick.py) and send messages via UDP to run_robot.py.
run_robot.py will then decide what to do based on these messages. 

Every message contains a set with all button conditions:

msg = {
    "ly": 0,    
    "lx": 0,   
    "rx": 0,   
    "ry": 0,    
    "L2": 0,        
    "R2": 0,        
    "R1": 0,       
    "L1": 0,        
    "dpady": 0,        
    "dpadx": 0,          
    "x": 0,          
    "square": 0,          
    "circle": 0,            
    "triangle": 0,         
    "message_rate": MESSAGE_RATE,
}

A joystick can move from -1 to 1. So half speed would be 0.5.
All buttons can be 1 (pressed) and 0 (released). 

The demo program will go through all the movements the Pupper can do. This will make it easier to find the movement needed.
![ps4setup](https://user-images.githubusercontent.com/111742779/186139147-b46a3dbc-b959-444c-8390-77a97573bff7.png)

