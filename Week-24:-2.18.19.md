Monday: 
President’s day — no school!

Tuesday:
(finish)
Wednesday:
(finish)

[[images/IMG_0034.JPG]]
image: RPi set-up with cypress and motor connections. The white wire between the slush and mult-interface board is the one we are using to send the encoder trigger.

Thursday: 
Doug and I continued testing the motors and found that, as they did yesterday. It seemed that the encoder trigger would only work 6/7 times. This is a problem in the context of the Chladni Plate project, and really any project, because if the encoder doesn’t trigger, it will break our project. So, we decided to look into the cypress code that Miles was working on yesterday, to track or logic and hopefully find an inconsistency there. We thought a good way to do so would be to use a print statements in our cypress code, rather than the debugger, because it seemed as if the debugger made the cypress code interact with our system in a way that it shouldn’t. However, after much testing with printf() and python functions, we found that the only way to create a console print statement was through a UART interface, which seemed to more trouble than it’s worth. So, we started looking into the logic of the cypress. After a lot of very inconsistent testing, we found that running it in debug mode seemed to make it run in weird ways. So, we tried to burn our cypress outside of debug mode and neither the trigger nor the encoder reading worked. Tomorrow we will continue looking into our logic even more deeply. 

Friday: 
We tried to figure out print statements for the majority of the period. found that there was something called “Touch” that would work and I downloaded the correct application that would work with our cypress model, which was Cypress 5SL. When Doug came, we switched gears and continued testing and monitoring values in the python code. It seemed as if some of the values we were getting were the same as the commands we were sending it. Therefore, it would sometimes stop at seemingly-random values and skipping over some of the other trigger values we were sending. This inconsistency was a problem because it was skipping the correct trigger value 1 out of 10 times, which would lead to a major problem in our Chladni Plate project. We had a feeling that there was something wrong with how our commands were being sent or the path those values took, because it looked as if they were ending up in the wrong place. Our goal for next week is to analyze the signal paths using a logic analyzer to hopefully shed more light on what is happening.