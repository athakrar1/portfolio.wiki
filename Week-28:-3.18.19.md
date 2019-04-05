Monday: absent -- out of town

Tuesday:
- shoulder motor no longer moves, but the other two motors still move. However, these two motors don't function as expected: they moved in random directions on any given run, in spite of us defining which direction they are to move, for no obvious reason 
- we reverted back to testing with out test file (which has the bare minimum complexity and code) and tested one motor at a time, with various encoder triggers that we knew the exact values of. 
- Mr. Harlow saw that we were setting our overcurrent too high (6000 instead of 2600), but even lowering that value did not change the state of our machine. 

Wednesday: 
- started looking at the datasheets that Mr. Harlow began compiling with various settings. 
- Field trip to a Montecito Bank and Trust Datacenter. learned about data security, how they manage hardware failures, and how they stored information. super cool!
- stayed an hour or two after school and tried to 1. understand the datasheet and various settings that are possible and 2. figure out how to implement these different settings in our code. While the settings I worked with didn't actually work and I'm not certain if I was doing it correctly, I ended up learning about how the code works a lot better, and that will hopefully help me as the project progresses. Mr. Gibson told me as I was leaving that Mr. Harlow had found our shoulder motor had been tightened too much so there was a lot of friction on it that increase the torque by a tenfold. I will talk to harlow about that tomorrow. Also, I got to help Mr. Miller with servo problems on a project he was working on!

Thursday: 
- talked to Harlow about the tragedy that it our shoulder :(
- tested the shoulder, it works now but we should still fix ti and make it work even better!
- continued looking at the data sheet. found the different parameters necessary to set and use the motor.py, stepper.py, L6470Registers.py files and the data sheet to help us determine which values would work well. The numbers didn't make much sense to us in the data sheet, and even with the help a mentor, we were unable to come to a conclusion. 

Friday:
- used Mr. Harlow's spreadsheet to find values to test in our settings. 
- wrote a function in motor.py to set values to various registers on the slush. using this function and our new setting values, we then tested the shoulder motor make sure the motor still worked with the new values. 

