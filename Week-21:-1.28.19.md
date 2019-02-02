Monday: 
We spent most of the day troubleshooting why the motor was moving on initialization.After much testing, we found that we had to use, again, the 
'''' while shoulderM.isBusy() '''' 
line of code, again. It was interesting because it was only necessary for initializing the shoulder motor, but nothing else. We also found that the stepper functions were giving us different results than the Motor functions in this respect. Finally, we began editing our code to make it compatible with the new cypress library. After doing so (and testing that it was working properly), we started trying to figure out why our kivy was being difficult. Our kivy not only was exiting the code when we tried to maximize it, but also would not respond to commands properly, had weird dimensions for its buttons that were not set by us, and would no longer open as a full screen. My partner and I were working on trying to fix that for the rest of the period. 

Further, we found that while we edited our main.py code to be compatible with VMiles, all of our helper libraries were not updated and would therefore crash. Our next step, after solving our kivy issues, would be to edit all of those. 

Tuesday: 
-tried to figure out why our kivy was weird. after much trial and error, realized that it had to do with our resolution on our image (we got a new one but never fully changed all of the settings). after that was fixed, we started trying to get the encoder values to work properly. the interfacing code didn't work so Miles said he would work on that. it kept returning all 0xffff or 0x00, which meant that signals were not being sent properly. we had no idea what to do, and after testing the code many different ways (and testing various kinds of code), we were unable to figure out what was wrong. 

Wednesday: 
-encoder values weren't working and miles said he'd work on that. while we waited, we tried to get our servo working. 
-many errors in the cyprus data rpi so we spent most of the period combing through it, understanding the code deeply (period, compare mode, and compare), and 
-tried logic analyzer. got signals but realized after altering this, that the signal we saw was just the preset signal from the logic analyzer. so, we actually weren't getting anything. 

Thursday: 
continued working on servo code
-spent much of the period experimenting with various values (period -- 0.02 tp even 200), (port -- used to be 4 and 5 but it's 1 and 2 now? maybe?), and compare (supposed to be .001-.002, but i'm not sure if that supposed to be 1000-2000 bc that's how it was in the old code). 
-plugged in a new servo. it was always engaged, but seemed to not be receiving a signal. it would engage even when we weren't running our code
-tried doug's code that worked on his set-up at home. it didn't work/produced the same results as our code. confused:?
-plugged in a logic analyzer and weren't able to pick any signals up

Friday: Helping out with DPEA interviews at La Colina Junior High School all day. 
