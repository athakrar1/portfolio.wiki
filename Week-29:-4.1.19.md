Monday:
- caught up on what we had been doing before break. 
- miles started working on the cypress board again because we had determined that there was something wrong with the firmware
- started caning settings
- learned about stall current, which is the current at which the motor can tell that it’s not moving. so, the stall current is larger than the max current and overcurrent. essentially, when the motor is at that current it tells the slush that it is not moving and that something malfunctioned — the current is greater than the max current to account for back emf and combating that. 
- found that our arm (testing the elbow joint) wouldn’t work properly with the simple move command. It wouldn’t stop when it was supposed to. We are not sure why because when we stopped it still wasn’t working, in spite of taking out the cypress chip. 

Tuesday:
- worked on elbow and wrist joint settings
- found that the movements of the arm that wouldn’t stop were due to micro stepping settings (it was set to move linearly rather than rotational, so itshardcoded values were not calibrated for our specific gear (trains) and set-up). so, we lowered the value and it stopped so we just need to adjust our values. 
- started trying to get our frequencies to work again but it isn’t… kept getting bad file descriptor errors and it seems like when we had that merge conflict last month, we may have deleted some functions that we had written earlier. this is a problem because we don’t know what is missing and therefore will have to rewrite much of the code/don’t fully understand what’s happening and all of the errors that are occurring. 

Wednesday: 
- worked on making frequency sliders work. nothing was working. debugged the code and really didn’tget that far, switched out the rpimib commands for cypress commands in speaker.py and other files. 

Thursday:
Edited some bugs in our code. using an oscilloscope, we tried to see if signals were being sent to the square and circle plates. after confirming that the oscilloscope settings were correct and seeing what the signals are supposed to look like by connecting it to the kundts tube, we headed to our machine and did some different kinds of testing. it seemed like the plates were not receiving signals. then, we switched to see if the cypress chip was sending signals to our signal processor. We looked at the cypress schematic to determine what the correct pins were and hooked up our logic analyzer, and we will be analyzing the signals tomorrow. 

Friday:
Tested the kundts tube code on our set up to see if it was a problem with our software or our hardware — the code should work with any version of the firmware on the cypress and other chips on our project. Since there were a lot of factors that had been changed, we tried doing it on their image but it wasn’t really working because there was a lot extra, and a lot missing, and we didn’t want to alter their environment. 

