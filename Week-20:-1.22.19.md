Monday: MLK day

Tuesday: 
At the beginning of the period, we took off multi interface board and realized that our testing wasn’t thorough enough. We knew the slush worked but were using our old Raspberry Pi, so we decided to switch that out for a new board and see if there was any change. Unfortunately, there was not. Mr. Harlow then gave us a brand new Raspberry Pi, which we found actually made our motors act even more inconsistently than before. We tried moving the motors only in one direction (two commands with a break in between them, but the motor only moves clockwise), but that still was inconsistent only for the second command. We thought it may have had something to do with the “resetDev” function, and tried to reset the board and all of its settings after every move command. However, Mr. Harlow told us that the resetDev function doesn't reset the more permanent chip settings to that which is set in the code, but to its preset, built-in settings. So, we stopped experimenting with that and decided to try a different motor. Once we did that, we realized that it was, in fact, the motor that was the problem. We tried it with two other motors beyond the two we had already tested, and found that it was only the one kind of motor that we were testing with (and that is in our exhibit) that did not respond to commands properly. It was peculiar because it worked on Harlow's setup. When we tested our exhibit, we found that the motors moved an amount that was plausible but could only move in one direction. We know that there is something missing from our code, but aren't entirely sure what it is. Our goal for tomorrow is to either determine that or see if it's possible to switch out our motors for something more usable. 

Wednesday: 

-tested old raspberry pi and new one.

Thursday: 
-added back multi-interface board and the problems did not persist. 
-zeroed encoders
-cleaned up our stuff

Friday: 
-started changing the code to be compatible w mile's Cyprus_Data_Forwarding functions. got paul to add that file to our package

-it kept shutting down whenever we clicked the side of the screen to expand it, but we weren't sure why that was.  

-spend a lot of the period trying to figure out why our motor mvoed upon initialization when it did not, previously. 