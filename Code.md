volatile boolean turn;

volatile boolean up;

const int CLK=2;// reading input clk//

const int DT=3;//reading input dt//

const int SW=4;//reading sw//

#include<Servo.h>

Servo servo1;//including servo motor//

int p=0;//angular position of servo motor//

#define motor_p1 10;//motor pins//

#define motor_p2 11;


void isr()

{
  delay(4);

  if(digitalRead(CLK))

  {

    up=digitalRead(DT);
  }

  else

  {

    up=!digitalRead(DT);

    turn=true;
  }

}



void setup() 

{
  pinMode(CLK,INPUT);

  pinMode(DT,INPUT);

  pinMode(SW,INPUT);

  digitalWrite(SW,HIGH);


  attachInterrupt(0,isr,FALLING);

  Serial.begin(9600);

  Serial.println("start");

  pinMode(motor_p1,OUTPUT);

  pinMode(motor_p2,OUTPUT);

  servo1.attach(8);

servo1.write(180);

  }


void loop() 

{
  int Rotatoryposition=0;

 const int maxrotation=100;

 if(!(digitalRead(SW))// to check if button is pressed//

 {

  if(RotatoryPosition==0)

  {

    else

    {
      RotatoryPosition=0;

      digitalWrite(motor_p1,LOW);//turn motor off

      digitalWrite(motor_p2,LOW);

      serial.print("reset ");

      serial.println(Rotatoryposition);

    }

  }

if(turn)//runs if rotation is detected//

{

  if(up)

  {

    RotatoryPosition++;//count of rotation is incremented//
    
  }

}

else

{ 

  turn=false;//remain off if rotation is not detected//

}


if(rotatoryposition>0&&rotatoryposition<100)

{
  digitalWrite(motor_p1,HIGH);//motor runs in forward direction//

  digitalWrite(motor_p2,HIGH);

  for(p=140;p<170;p++)//servo motor goes from 140 to 170 degrees

{

  servo1.write(p);

  delay(100);
}

for(p=170;p>=140;p--)//servo motor goes from 170 to 140 degrees

{

  servo1.write(p);

  delay(100);

else

{

  serial.print("max no of turns reached");//if max position is exceeded//

}



}

}

}