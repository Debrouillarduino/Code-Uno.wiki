# Welcome to the Code-Uno wiki!
    #include <Servo.h>
Servo myservo1;  // create servo object to control a servo
Servo myservo2;  // create servo object to control a servo

void setup() {
  myservo1.attach(10);  // attaches the servo on pin 9 to the servo object
  myservo2.attach(11);  // attaches the servo on pin 9 to the servo object
}

void avant() {
  myservo1.write(0);  
  //myservo2.write(180);
  }

void arriere() {
  myservo1.write(180);  
  //myservo2.write(0);
  }

void droite() {
  myservo1.write(180);  
  //myservo2.write(180);
  }

void gauche() {
  myservo1.write(0);  
  //myservo2.write(0);
  }

void loop() {
  avant();
  delay(1000);
  arriere();
  delay(1000);
}