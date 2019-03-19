Monday: 
During our testing today, we discovered a problem with our Kivy files -- it would run multiple functions that we, the user, did not call. After talking to Mr. Harlow and having no idea why that was, we decided to continue moving forward with our testing. However, it was difficult to do testing when we weren't able to fully control our arm. We soon deemed it a problem worth addressing and started debugging the cypress to see what was happening.  

Tuesday: 
Our cypress debugger stopped working. We soon realized that our cypress license had expired, so we had to renew that before beginning. Then, when we debugged, we found that everything was working as it should. That being, the functions we called were being called, and it was only once it reached the Python code that the extra functions were being called. We looked into the Slush code and did not see anything changed or out of the usual, so we determined the root of the problem must have been the Kivy. However, this didn't make any sense because we had not changed our kivy file, and this problem started just the day before. After looking at the Kivy file, we could not figure out what was wrong so we checked our wiring with the tablet and unplugged all unnecessary cables. 

Wednesday: 
After working with Wade and Ken, we found a setting on Github that stopped our Kivy from sending multiple commands. It seemed to have something to do with our touch (on_press) command that was conflicting with another, and making it not work. In all honesty, the way it was, originally, should have worked too, but Kivy is sometimes weird like that. 

Thursday:
Today, we worked on tackling the encoder problem. We continued looking into the code, deleting any functions that we had experienced problems with (if motor.isbusy(): wait, for example). We also checked all of our Slush board settings. This still did not do anything.

Friday: 
We did a lot of cypress debugging and using that tool alongside the logic analyzer, found a simple bug in the code that affected all of our encoder readings. We handed it off to Miles about it and he did some more work with the code.




