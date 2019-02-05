Monday: 
We spent most of the day troubleshooting why the motor was moving on initialization.After much testing, we found that we had to use, again, the 

> while(shoulderM.isBusy()): 

line of code, again. It was interesting because it was only necessary for initializing the shoulder motor, but nothing else. We also found that the stepper functions were giving us different results than the Motor functions in this respect. Finally, we began editing our code to make it compatible with the new cypress library. After doing so (and testing that it was working properly), we started trying to figure out why our kivy was being difficult. Our kivy not only was exiting the code when we tried to maximize it, but also would not respond to commands properly, had weird dimensions for its buttons that were not set by us, and would no longer open as a full screen. My partner and I were working on trying to fix that for the rest of the period. 

Further, we found that while we edited our main.py code to be compatible with VMiles, all of our helper libraries were not updated and would therefore crash. Our next step, after solving our kivy issues, would be to edit all of those. 

Tuesday: 
Today, we tried to figure out why our Kivy was looking weird. after much trial and error, realized that it had to do with our resolution on our image. This occurred because when we got a new one from Paul, we never fully changed all of the settings. After that was fixed, we started trying to get the encoder values to work properly. However, the interfacing code didn't work so Miles said that he would work on that. The encoder kept returning all 0xffff or 0x00, which meant that signals were not being sent properly. Having no idea what to do, and after testing the code many different ways (and testing various kinds of code), we were unable to figure out what was wrong. 

Wednesday: 
Our encoder values continued to not work after Miles's edits, so he said he would continue making edits. While we waited, we tried to get our servo working. We found many errors in the Cyprus_Data_RPi so we spent most of the period combing through it and understanding the code and its various settings deeply (period, compare mode, and compare). Then, we tried to use the logic analyzer to see what was happening to he servo signals. On the logic analyzer, we were receiving signals. However, after altering the signals we sent to the servo pins, we realized that the signal we were receiving was just the preset signal from the logic analyzer. So, we actually weren't getting anything from the signal pin, and were back to square one. 

Thursday: 
On Thursday, we continued troubleshooting servo code. We spent much of the period experimenting with various setting values, most notably the period and port. According to Miles, the period was supposed to be 0.02 and the port, 4. However, looking at our previous code and how the new code works, this felt odd. So, we tried period values by multiplying 0.02 by various powers of ten. Further, we plugged two servos in -- one in port 4, one in 5, so we could test which was which. Finally, we tested with the compare modes, which were supposed to range between 0.001 and 0.002, but we weren't confident in those values either. We underwent the same method as we did with the period values, in that we systematically tested multiplying it by increasing powers of 10. Nothing changed, so we tried plugging in a new servo. Similar to our old servos, it was always engaged, but seemed to not be receiving a signal. It would engage even when we weren't running our code. We tried some of Doug's older code code that worked on his set-up at home. This test produced the same results as our code. With Doug's code, we plugged in a logic analyzer and still weren't able to pick any signals up. My partner and I are confused, and unsure of what our next steps are. 

Friday: Helping out with DPEA interviews at La Colina Junior High School all day. 
[[images/IMG_4233.JPG]]
Figure 1: found Kyle Cekada's brother!
[[images/IMG_4238.JPG]]
Figure 2: Found Alexa Hellman's brother!
[not sure why the photos are upside down?]