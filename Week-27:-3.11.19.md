Monday: 
The encoders are working again! We continued testing our code and found another problem -- it seemed like it wasn't stopping at the right place. We couldn't figure out why, because it didn't seem like the cypress was sending out commands for it to stop. After looking more into it, we were unable to determine what was happening. 

Tuesday: 
My partner and I finally got our 

Wednesday: 
We found that there was something happening with our arm, now, which was like a "phantom trigger." Our arm would stop halfway through its path, but would not trigger. Then, we would run it again, and it would reach its trigger point. This happened consistently both when it went downwards, and when it went upwards. The phantom stopping points were consistent, but were different depending on the direction our arm moved. We were baffled, after determining that this wasn't due to a sleep timing out or a preset stop value that we had overlooked. We also added bubblewrap to our project so it would be less likely to self destruct during testing periods.

Thursday: 
We updated our cypress code yet again to ensure that this wasn't a problem that had been fixed by Miles. Then, we debugged the cypress and found that the data processing seemed to work, but it was the transfer of data between the cypress and Slush. This is at least our initial thought, because we really can't figure out what's happening.

Friday: 
Worked with Wade, Ken, Doug, and Mr. Harlow to try to diagnose where our problem lied in our "phantom triggers." However, for most of the day, it seemed as if the trigger was working as it should have. We found that there were some points at which it would not trigger at all and we would have to manually trigger the switch on the slush board, and that, too, was inexplicable. We think it has something to do with the slush code or settings, but are unsure as to what those could be. Our next step is to continue debugging our cypress to trace specific commands that seemed to be sent incorrectly when observed on the logic analyzer.