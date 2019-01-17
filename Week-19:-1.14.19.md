Monday:
We spent the entirety of the period testing our motors. This entailed changing the parameters, ports, and found that the only thing that affected its motion was the current. That parameter, and the “setMaxSpeed” function. This was because it seemed that since we wanted it to move so fast that it was unable to process our commands and simply  twitched. Through our experimentation and research, we learned about “overcurrent.” We used this knowledge to edit our overcurrent, and accel and decel currents, to see if that affected anything. They didn't. We found that in some cases, the motor twitched because we had sent so much that it was overloaded and stalled. Then, we determined that the motor malfunctions weren’t an issue with the Slush or motor itself because we changed ports. At the end, we decided to switch out the slush engine because it seemed as if it was sending corrupted signals that were not what we intended. 

Tuesday: 
Tested a new image on Mr. Harlow’s slush engine and raspberry pi test board setup. We used his image with Wade’s Motor Test code on it, in a way that was supposed to be configured properly. As we tested our motor on the setup, it appeared to work. Motor Test worked perfectly, so we switched to the simple_move.py file. The move function worked as we adjusted speed and distance, but the run function would not work. We learned that it had to import stepper in a specific way, and we decided that since it worked on the MotorTest file, it should not be any different on the simple move. With that, we switched back to our old image, to see if that would work on the new slush setup. If it did, we would know the issue with our project was in our hardware, rather than the software. However, when we put the new image in, we ended up having similar results. Both the move and run functions did not work properly. While the speed and direction was consistent, both functions did not work when there were two consecutive commands sent, ending at different distances every time, no matter the command sent. We were still unable to solve this problem and will continue trying to work on that tomorrow. 

Wednesday: 
FINISH

[[images/IMG_4039.JPG]]
Image: Multi-interface board set-up. This has cypress version Miles plugged in, but we soon changed it to version 2. 


