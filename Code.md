const int clk=2;              //defining clk to arduino pin 2//

const int dt=3;                //defining dt to arduino pin 3//
 
const int sw=4;              //defining sw to arduino pin 4//


int counter=0;            //initialising count to 0//

int state;               // state of clk//

int laststate;           //previous state of clk//


#define motor_p1 5      //defining motor pin 1 to arduino pin 5//

#define motor_p2 6      //defining motor pin 2 to arduino pin 6//

#include Servo.h       //including library for servo motor//

Servo.servo1;

Servo.servo2;

int p;                //defining angular position of servo motor 1//

int q;                //defining angular position of servo motor 2//
 


void setup() 

{

  pinMode(clk.INPUT);    //setting encoder pins as inputs//

  pinMode(dt,INPUT);

  pinMode(sw,INPUT);

  pinMode(motor_p1,OUTPUT);     //setting motor pins as outputs//

  pinMode(motor_p2,OUTPUT);

  servo1.attach(7);            //setting outpins pins for servo motors 1 and 2//

  servo2.attach(8);
  
  serial.begin(9600);

  laststate=digitalRead(clk);    //reading the value of clk and storing it in last state//

}

void loop()

{

 state=digitalRead(clk);   //reading the value of clk and storing it in state//

 if(state!=laststate)      //comparing state and last state to check if the encoder is rotated//

 {

  if(digitalRead(dt)!=state) //comapring st and state values//

  {

    counter++;              //if dt!=state encoder is rotated in clockwise direction and hence counter is incremented//

  }

  else                      //if dt=state encoder is rotated in anticlockwise direction//

  {

    counter--;              //hence counter is decremented//

  }

  serial.println(counter);   //printing the counter value in serial monitor//

   rotate(counter);          //calling rotate function to rotate the dc motor after setting the counter value//

   servo1(p);                //calling servo1 function to run servo motor simulatneously//

 }

 if(digitalRead(sw)!=1)     //if switch is pressed counter is made 0//

 { 
                             
  counter=0;

  serial.println(counter);   //printing counter value in serial monitor//

 }

laststate=state;           //giving the value of state to last state//

}

servo2(q);                //calling servo2 function to run servo motor 2 for cutting//

}


void rotate(int counter)

{

  int i;                      //initialising i;

  for(i=0;i<=counter;i++)

  {

    digitalWrite(motor_p1,HIGH);    //motor rotates in one direction//

    digitalWrite(motor_p2,LOW);

  }

   digitalWrite(motor_p1,LOW);       //motor stops//

   digitalWrite(motor_p2,LOW);

  return;                          //returns back to the loop function//

}

void servo1(int p)

{

  for(p=140;p<=170;p++)

  {

    servo1.write(p);         //servo motor runs in one direction//

    delay(10);

  }

  for(p=170;p>=140;p--)

  {

    servo1.write(p);         //servo motor runs in opposite direction//

    delay(10);

}

void servo2(int q)

{

  for(q=0;q<=180;q++)

  {

    servo1.write(q);       //servo motor runs in one direction//

    delay(20);

  }

   for(q=180;q<=0;q--)

  {

    servo1.write(q);     //servo motor runs in opposite direction//

    delay(20);

  }

}

