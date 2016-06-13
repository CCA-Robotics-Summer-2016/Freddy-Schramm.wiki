

Questions. I am wondering how to go about ordering your program based on what you want it to do. I know some parts of code don't matter whether their in order or not but I would like to know what those would be.





I started out trying to figure out where to place my light sensor code in the code from the last class. I figured that I will 
 write a this statement.

I had a hard time figuring out how to go about writing up the code so I spoke with gina and we brainstormed this code here.

  if (testUltraSensor == true) {


    //checl light sensors
  

 
 if (analogRead (leftLDR) > analogRead (rightLDR) ) {
    // Left motor reverse
    digitalWrite (in1, LOW);
    digitalWrite (in2, HIGH);
 
    // Right motor forward
    digitalWrite (in3, HIGH);
    digitalWrite (in4, LOW);
  } 
  
  else {
    // Left motor forward
    digitalWrite (in1, HIGH);
    digitalWrite (in2, LOW);
 
    // Right motor reverse
    digitalWrite (in3, LOW);
    digitalWrite (in4, HIGH);
  }
}





  long duration, distance;

  // send the pulse
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2); // low for 2 microseconds
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10); // high for 10 microseconds
  digitalWrite(trigPin, LOW);
  duration = pulseIn(echoPin, HIGH); // measure the time to the echo
  distance = (duration / 2) / 29.1; // calculate the distance in cm
  if (distance < 20 || distance < 0) {
    // left motor
    digitalWrite (in1, HIGH);
    digitalWrite (in2, LOW);
    delay (1000);
    //right motor
    digitalWrite (in3, LOW);
    digitalWrite (in4, HIGH);
    delay (1000);

    //now go in opposit direction
    //left motor
    digitalWrite (in1, LOW);
    digitalWrite (in2, HIGH);
    delay (1000);
    //Right Motor
    digitalWrite (in3, HIGH);
    digitalWrite (in4, LOW);
    delay (1000);

    if (distance > 20 + 8 || distance > 0) {
      //left motor
      digitalWrite (in1, LOW);
      digitalWrite (in2, HIGH);
      delay (200);
      //right motor
      digitalWrite (in3, LOW);
      digitalWrite (in4, HIGH);
      delay (200);
    }

the problems I ran into the most was that the code would not go through for unknown errors in the code. I replaced all of the highlighted areas in red and they still would not go through. The error was " iso c++ forbids comparison between pointer and integer[ -fpermissive]"


I asked Dena About this error and she told me she has never seen it before. I ended up replacing this and just rewriting the code without a variable.

 if (distance < 200 || distance > 50) {
  

    // Action 1 check light sensors
    
    if ((analogRead (leftLDR) > analogRead (rightLDR) )) {
    // Left motor reverse
    digitalWrite (in1, LOW);
    digitalWrite (in2, HIGH);
 
    // Right motor forward
    digitalWrite (in3, HIGH);
    digitalWrite (in4, LOW);
 
  
  } else if ((analogRead (leftLDR) < analogRead (rightLDR) )) {
    // Left motor forward
    digitalWrite (in1, HIGH);
    digitalWrite (in2, LOW);
 
    // Right motor reverse
    digitalWrite (in3, LOW);
    digitalWrite (in4, HIGH);
    
 
}}}


The next problem that rose up was wiring. For some reason many of the wires were switched to different pins. This was something i noticed when I could not get the robot to start. I reorganized the wires to the proper pins.