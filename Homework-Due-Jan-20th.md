 I started having problems with my moters. I assumed It was my current programming so I attempted to modify the program but that did not Work. I then changed out the wires for my H bridge circuit and swapped the motors. The same moter did not work when plugged into the other side of the H bridge. I then plugged that moter directly into the battery and it still did not work. I even attached jumper wires to the pins and it failed to start. 
So I switched out those moters for the high torque ones Dena Ordered. Needing A Larger power source I grabbed my 12v battery to use for the power. 

Before I could test the program, I needed to find my other  Light sensor, since I could only find one. I decided to get as mush done as I could tonight and hope for the best when I go to class early and grab an extra one.

I edited my old light sensor and Ultrasonic with Serial Print lines to help me find out where everything is going.

After reviewing the schematic of the old setup requiring a 5 volt battery. I noticed the H bridge was connected to the arduino power supply and the Motor power supply. I was not sure If it would fry anything If i use a 12 volt battery So decided the best course of action would be to use a capacitor just in case. Not knowing where to place It in particular. I decided to ask andy, who said I should most likely ask Dena.

I asked Dena and placed a capacitor on the robot, however this did not make the robot start. I took the capacitor off and the robot started to move.

The robot was moving and reacting to the obstacles fine for a minute, then slowed down.

I tested out the robot with the new moters and everything moved extremely slow.  I double checked the schematic to make sure no wire was going anywhere It shouldn't to see if that might be the problem but that was not the case.



I then changed the delay to test if if would effect the speed of these moters since they are more powerful. Neither increasing or decreasing the delay had any effect.

I wanted to test the battery so I directly hooked one moter up to it. The motor moved faster than it did before, but then quickly stopped. I tried this again and again but the moter would not go, the battery had just run out of power.



Questions: Do I need to change the original setup of how to power the moters now that I have a more powerful battery? 


