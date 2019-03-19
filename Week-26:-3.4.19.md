Monday: 
During our testing today, we discovered a problem with our Kivy files. 

Tuesday: 
After working with Wade and Ken, we found a setting on Github that stopped our Kivy from run multiple functions that we, the user, did not call. 

Wednesday: 
Today, we worked on tackling the encoder problem. We continued looking into the code, deleting any functions that we had experienced problems with (if motor.isbusy(): wait, for example). We also checked all of our Slush board settings. This still did not do anything.

Thursday: 
We did a lot of cypress debugging and using that tool alongside the logic analyzer, found a simple bug in the code that affected all of our encoder readings. We handed it off to Miles about it and he did some more work with the code.

Friday: 
The encoders are working again! We continued testing our code and found another problem -- it seemed like it wasn't stopping at the right place. We couldn't figure out why, because it didn't seem like the cypress was sending out commands for it to stop. After looking more into it, we were unable to determine what was happening. 

