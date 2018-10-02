Monday: We continued our testing. When using the logic analyzer, one of the ground wires brushed against a 24 volt pin on the SlushEngine, shorting our board and starting a small fire. After switching out the Slush, we updated the configuration code on our image and started testing the pins and ports on the interface boards. We found that the pins were still working, but the ports were sending unpredictable signals. To combat this, we changed out our cyprus board. After testing the logic analyzer on another hardware setup, we found that our method of data intake was incorrect. Then, coming back to our original setup, we determined that the issue no longer lies in the hardware, but in the software. Our next step is to push our existing code to our GitHub branch, and reclone the Perpetual Motion code on the master branch.

Tuesday: We spent Tuesday trying to figure out why our gate wasn’t receiving PWM signals when running our program. In order to test our code, we inserted our image in a hardware configuration that was proven to work. However, even in this state the PWM was not picked up by the logic analyzer. We also compared our code to that uploaded on GitHub, and it seem to be the same, for the most part. At this, we determined that our image had an issue, rather than our hardware. 

Wednesday: On Wednesday, my partner and I work on transferring our files over to a new image. We did so using a flash drive, which proved to create issues. This is because we ended up transferring image configuration code that was outdated, and was the cause of many of our issues. After figuring this out, my partner and I redownloaded code from GitHub, set up our image once again, and began coding. 

I was out sick on Thursday and Friday.

[[images/IMG_2601.JPG]]
