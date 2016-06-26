Problem

I originally started to break down my old program that used the ultrasonic distance measure device with the moters. It did not originally work, giving me certain errors in code that should have went through. I didnt want to waist time so I just went of the class website and copied the code we used to demonstrate in class that was based off my original code and edit it from there

I had my arduino all set up with my more powerful moters. When I ran the code they did not go in the right direction. Instead of changing the code, I simply reversed the wires on the moter.

The moters were going alot slower than the cheap yellow moters that came with the class. I Checked to make sure my hardware was all connected and correct, which it was. Then I went into my code and uped the pwn speeds from 100 to 255, which ended up doing the trick

I field tested the robot. I turned it on and it went straight, but as soon as an obstical came in front of it it would stop and the moters wold not change directions. I noticed that my code was alright, but my wiering was messy and unorganized. I decided to pull it apart and rebuild the robot so It's nicer and coler coded correctly.
The moters would still not turn in the correct direction, So I changed the delay thinking the moteres would not have enought ime to respond. That did the trick, I placed a longer delay since these moters are slower than the yellow ones. 

I tested the robot again and it started to work, It avoided obsticals but suddenly only one moter started to work. I hooked that one moter directly up to the battery and it worked, so the moter was fine. I rebuilt that section of the hbridge and the problem still persisted. I looked at the program and double checked the loop was still going, it was, I even checked to make sure I had the right pins again and they were correct.

I uploded an older program to the arduino that would just test the h bridge and have the moters cycle through forward and backwards, to see if it was a problem with the moter or the Ultrasonic sensor communicating. 
The moter still did not work. In fact both moters were not working, they were going, but grinding to a hault and humming. At this point the arduino shut off due to a battery failure.

I talked to Michael about the situation. He told me the best way would be to install a new H brdge.

I installed one moter on the updated H bridge and ran the program to test it. It did not work, the moter did not even hum.


motors stopped working, arduino battery died.

talked to michael, installed new h bridge.


new h bridge dint work. Tried to follow wires, everything was hooked up, switched moter input, was in wrong side.