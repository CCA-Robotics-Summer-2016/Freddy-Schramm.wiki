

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









this is my code so far, I am still working on it

// Freddy Schrammm robot code for june 10th


// Control pins for the right half of the H-bridge
const int enable2 = 9; // PWM pin for speed control
const int in3 = 8;
const int in4 = 7;

//other half
const int enable1 = 6; // PWM pin for speed control
const int in1 = 4;
const int in2 = 2;

// ultrasonic measure Sensor
const int trigPin = 12;
const int echoPin = 11;



// light sensors
const int leftLDR = A0;
const int rightLDR = A1;
 


void setup() {

  Serial.begin (9600);

  // ultrasonic pins
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);

  // motors
  pinMode( enable1, OUTPUT);
  pinMode( in1, OUTPUT);
  pinMode( in2, OUTPUT);

  pinMode( enable2, OUTPUT);
  pinMode( in3, OUTPUT);
  pinMode( in4, OUTPUT);

  Serial.begin(9600);
  analogWrite (enable1, 200);
  analogWrite (enable2, 200);

}




void loop() {
  // put your main code here, to run repeatedly:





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

  }

  // if nothing is in front of the robot, it will do this
  else if (distance > 20 || distance > 0) {
    // left motor
    digitalWrite (in1, LOW);
    digitalWrite (in2, HIGH);
    delay (200);
    //right motor
    digitalWrite (in3, LOW);
    digitalWrite (in4, HIGH);
    delay (200);
    }
 
  
  
  
  
  
    // working on light sensor here
  
  
    if (distance <= 200 || distance >= 50) {


    //check light sensors
  

 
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



// think of using functions, name them other things
//example    void goForward ( int timeToMove) { PUT THIS IN THE DELATY

