I started by trying to combine code from the distance measure sensor tutorial and my motor drive tutorial.

First I dragged all the constant ints for the motor pins in before the setup, and I did the same with the constant ints for the sensor. I did the same for setup.


// Control pins for the right half of the H-bridge
const int enable2 = 9; // PWM pin for speed control
const int in3 = 8;
const int in4 = 7;

//other half
const int enable1 = 6; // PWM pin for speed control
const int in1 = 4;
const int in2 = 2;

// sonic measure
const int trigPin = 12;
const int echoPin = 11;

void setup() {
  
 Serial.begin (9600);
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

When I got to void loop I put in the first part of code for the sensor because I figured that would need to be on first before the motor gets going. 

digitalWrite(trigPin, LOW); 
  delayMicroseconds(2); // low for 2 microseconds
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10); // high for 10 microseconds
  digitalWrite(trigPin, LOW);
  duration = pulseIn(echoPin, HIGH); // measure the time to the echo
  distance = (duration/2) / 29.1;  // calculate the distance in cm

I put an if statement to turn the motor to the left if something is 20 cm in front of it. Here is where I ran into some problems I could not quite figure out how to have the senor recalculate which would be the most distance. 


  if (distance >= 20 || distance <= 0){
  // motors left
  digitalWrite (in1, HIGH);
    digitalWrite (in2, LOW);
 delay (200);
//Motors left
    digitalWrite (in3, HIGH);
    digitalWrite (in4, LOW);
    delay (200);
    
    
  }

At this point I wanted to test my robots hardware to see what would happen, but I realized I left my USB cord at class. Out of frustration, I decided to wait until the next day to test the robots hardware, and instead try and focus on the code for now.

I figured since I cant figure out how it can decide which distance is greatest between two, I would make it just keep turning and advancing to a distance greater than 20 cm so I wrote this code.


if (distance > 20){  digitalWrite (in1, HIGH);
    digitalWrite (in2, LOW);
 delay (200);
//Motors left
    digitalWrite (in3, HIGH);
    digitalWrite (in4, LOW);
    delay (200);}

This is just a way for me to test it tomorrow if my theory works, and can get some one on one help with other instructors.

I plugged in my bot with my program and the problem I had come up was that it would just nudge back and forth constantly. No matter how close something was to the sensor. At first I adjusted the sensor to detect things farther away to see if that was the problem but it was not. Then I changed the > symbol to < , thinking it was just a problem with greater than or less than, it was not.

I then realized I might have some code missing that was from the original ping code, I left out if (distance = 20 || distance <= 0), thinking that Might for some reason unknown to me affect the performance. I placed that in the if statement and it did nothing.


I started noticing that the motors were moving an a pattern, no matter what came in front of the sensor. I felt that the motors must not even be receiving the sensor signals and must be jut running through a loop so I double checked that part of the code.

That part seemed to be alright, I wanted to run the program that tests the sonic Distance sensor to see what kind of readings I was getting from it. I uploaded the program and opened the serial monitor. The code was transferring just fine.


I looked back at both of my if statements and I realized I had them both set for , If > than 20. I changed one to < hoping this would solve the problem, then tested my motors and they went forward when nothing was within 20 cm of it, but when I placed an object closer, it nudged back and forth again.

I looked back in my original code, And realized I did not put an "else" before my second function. I did this and the motor reveres without nudging.

I placed a function in to make the robot turn left and right for 1 second in each direction, now the problem was to make it chose a direction to go into. I added a function within the function stating that if the  distance was greater than 20+10, go forward. if not, it would continue to turn unless it found a distance greater than 28.