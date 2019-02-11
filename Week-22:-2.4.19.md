[FINISH THIS]
Monday: 

Working on making the encoders work. Last Friday, my partner worked on an external console that was specifically for testing. However it seemed she (working with a mentor) was not able to figure out what was wrong. Today, we started off the period rewriting Miles's read encoder function, thinking that maybe his code was incorrect. We found our bit commands using the encoder spec sheet. Our new code didn't work, either. Then, we went back to the set up to test older versions of the code but it seems that nothing was working. In the end, we found that there was something happening with the channels -- that being, that the various encoder connectors could not be connected all at once. However, when there were only two or even one plugged in, they would work and read back the location points perfectly. Tomorrow we will continue troubleshooting.

Tuesday: 
-continued working with miles to troubleshoot in pd 1. 
-worked w doug on the test board set-up to see data processing. 
we consulted the cypress code on the computer and tested the congruency between the return values of the cypress's read_encoder function, the raspberry pi's, and the encoder itself, to see what connections were incorrect. We found that all encoders seemed to emit the same values on both the cypress and the pi, and it seemed to be some sort of default value because it wasn't affected as we changed the encoder's location on the motor.

Wednesday: 
-pretty much just watching miles work

investigated clock cycles and spi protocols, as well as 

we thought it had something to do with our clock cycles, which were shown to be erratic on our digital logic analyzer. We found that to not be the case upon switching to an analog logic analyzer, and ended up confused, again. 

Thursday: 
-kindof made things work w doug
-did some testnig but with his image and his alter code. using unit_test.py, it worked? tried our image, it still didn't work. seems like something is wrong w our image. but also the cypress code. but we don't know what is wrong with it bc doug's is pretty much the same as miles's, but cleaner. tbd