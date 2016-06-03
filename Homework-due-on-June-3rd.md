

Two things I learned:

I learned how to properly place and change PWM's to get gradient effects in arduino, slowing the motors for turning.

I learned how to troubleshoot with the hbridge. Dana clarified how to go about testing the motors speed by just going up by 50 pwm's until I see a noticeable difference.



Questions:

Why are we using three pins on the arduino for each motor. does one control the speed?

What is the best way to make the motor go left and right? Slow down one of the wheels?



I want to learn about:

I want to learn more about how to easily change between direction using pwms.

I would also love to learn about more complicated H bridges.





Problems:

When putting the robot together, I found that only one motor worked. I checked my hardware to see if a wire was in the wrong place, that ended up being the problem.

I had a similar issue when I wanted the motors to stop, only one did. I checked the hardware again and that was not the problem. I looked more closely at my code and found that the sketch was only set to shut off motor 2. I quickly fixed that by adding a digital write LOW for motor 1.


I had some difficulty figuring out how to make one motor turn slower than the other so it could turn. I asked dana If she could help clarify it for me. She mentioned I would have to use PWSm. That immediately jogged my memory and I went about adjusting the pwm for a motor from 200 to 400


