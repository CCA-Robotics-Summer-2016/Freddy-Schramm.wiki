Problem

I originally started to break down my old program that used the ultrasonic distance measure device with the moters. It did not originally work, giving me certain errors in code that should have went through. I didn't want to waist time so I just went of the class website and copied the code we used to demonstrate in class that was based off my original code and edit it from there

I added a turnaround function in the code that worked for my leff powerful robot and dragged it into the correct place into this code. I hit the checkmark and the code was se to go. I tested it on my older robot and it did not work. I looked in the code and I noticed I put "else" instead of "if" I changed this and tested the robot and it worked just fine. Now I took my robot apart and upgraded it with more powerful moters.

My robot would not work. I tried again and again but the robot would not start. I checked the battery, it was fine, I checked my connections, they should have been fine. I asked for help, and Michael pointed out that my breadboard was coming apart and not making a good connection. I fixed this.

I had my Arduino all set up with my more powerful moters. When I ran the code they did not go in the right direction. Instead of changing the code, I simply reversed the wires on the moter.

The moters were going alot slower than the cheap yellow moters that came with the class. I Checked to make sure my hardware was all connected and correct, which it was. Then I went into my code and uped the pwn speeds from 100 to 255, which ended up doing the trick

I field tested the robot. I turned it on and it went straight, but as soon as an obstacle came in front of it it would stop and the moters wold not change directions. I noticed that my code was alright, but my wiering was messy and unorganized. I decided to pull it apart and rebuild the robot so It's nicer and coler coded correctly.
The moters would still not turn in the correct direction, So I changed the delay thinking the moteres would not have enought ime to respond. That did the trick, I placed a longer delay since these moters are slower than the yellow ones. 

I tested the robot again and it started to work, It avoided obstacles but suddenly only one moter started to work. I hooked that one moter directly up to the battery and it worked, so the moter was fine. I rebuilt that section of the h-bridge and the problem still persisted. I looked at the program and double checked the loop was still going, it was, I even checked to make sure I had the right pins again and they were correct.

I uploaded an older program to the Arduino that would just test the h bridge and have the moters cycle through forward and backwards, to see if it was a problem with the moter or the Ultrasonic sensor communicating. 
The moter still did not work. In fact both moters were not working, they were going, but grinding to a hault and humming. At this point the Arduino shut off due to a battery failure.

I talked to Michael about the situation. He told me the best way would be to install a new H brdge.

I installed one moter on the updated H bridge and ran the program to test it. It did not work, the moter did not even hum.

I followed the wires and everything was hooked up right to my knowledge. I switched the moter wires from one jack to another thinking I just hooked it up to the end not receiving power. I was right. The moter ran perfectly. I hooked up the other side.

I tested the robot again and this time it ran perfectly. So I could accurately test the code.
 The robot ran well, but it's turns were still off by a lot and it was turning around in 180 degrees rather than 90. I shortened the delay to account for the slower moters even more.

