# Movement & obstacle detection
### subsystem name :movement controlling & connecting controlling and interaction 
### fabrication plan:
This sprint will consist of the 4 wheels connected to the base that is chassis with the help of motor clamps , for this caterpillar track is used for the flexibility of the movement of which all the four wheels are connected with the   60-rpm dc motors allow for movement. The motors are connected with 2 motor drivers and are connected to the Arduino and powered by a battery. The Arduino will have the code in it so as to enable the bot to perform the four functions given below -
1. Forward movement 
2. Turn left/right while moving forward movement 
3. Backward movement 
4. Turn left/right while moving backward movement 

An ultrasonic sensor is used for the obstacle detection .it is placed in the front of the bot which will perform its function of obstacle detection will & look for the obstacles. The bot will stop when finds the obstacle.
 the base of the bot will be fixed with the sharp plough sort of instrument which will plough the soil so the seed can be sowed.to cover the soil a roller is also fixed behind the bot which will cover the soil after the seed is sown.

### Integration aspect details :

* one hole has to drill in the chassis through which the seed can be thrown out of the selector on the ploughed soil  
* the seed will be passed by another subsystem that is seed dispensing unit.
* a foam sheet has to fix in front of the bot so as to place the ultrasonic sensor to detect the obstacle the 3mm foam sheet which is of dimensions 15*15.


### program for the movement & ultrasonic sensor
#define echopin 42
#define trigpin 44
int seed1=22;
int seed2=24;
long duration;
int distance;
void setup() {
  pinMode(echopin,INPUT);
  pinMode(trigpin,OUTPUT);
  pinMode(seed1, OUTPUT);   //Set CW as an output//
  pinMode(seed2, OUTPUT);
    Serial.begin(9600);

}
int en1=2;
int in1=3;
int in2=4;
int in3=5;
int in4=6;
int en2=7;

void forward()
{
  digitalWrite(en1,HIGH);
  digitalWrite(en2,HIGH); 
  digitalWrite(in1,HIGH); 
  digitalWrite(in2,LOW);
  digitalWrite(in3,HIGH); 
  digitalWrite(in4,LOW);  
 
}

void backward()
{
  digitalWrite(en1,HIGH);
  digitalWrite(en2,HIGH); 
  digitalWrite(in1,LOW); 
  digitalWrite(in2,HIGH);
  digitalWrite(in3,LOW); 
  digitalWrite(in4,HIGH);  
    

}
void left()
{
  digitalWrite(en1,HIGH);
  digitalWrite(en2,HIGH); 
  digitalWrite(in1,LOW); 
  digitalWrite(in2,HIGH);
  digitalWrite(in3,HIGH); 
  digitalWrite(in4,LOW);  

 
}
void right()
{
  digitalWrite(en1,HIGH);
  digitalWrite(en2,HIGH); 
  digitalWrite(in1,HIGH); 
  digitalWrite(in2,LOW);
  digitalWrite(in3,LOW); 
  digitalWrite(in4,HIGH);  

}
void stop()
{
  digitalWrite(en1,LOW);
  digitalWrite(en2,LOW); 
  digitalWrite(in1,LOW); 
  digitalWrite(in2,LOW);
  digitalWrite(in3,LOW); 
  digitalWrite(in4,LOW); 
     
}

void loop()
{    
    digitalWrite(seed1,LOW);
    digitalWrite(seed2,LOW);
  while(Serial.available())
  {
  char data=Serial.read();
    if(data=='F')
    {    digitalWrite(seed1,LOW);
        digitalWrite(seed2,LOW);
      forward();
    }
        else if(data=='B')
    {
      backward();
         digitalWrite(seed1,LOW);
         digitalWrite(seed2,LOW);
    }
        else if(data=='L')
    {  
      left();
       digitalWrite(seed1,HIGH);
       digitalWrite(seed2,HIGH);
    }
        else if(data=='R')
    {   digitalWrite(seed1,LOW);
        digitalWrite(seed2,LOW);      
      right();
    }
     else if(data=='S')
    {   digitalWrite(seed1,LOW);
        digitalWrite(seed2,LOW);
      stop();
    }
       
  }

}

### built subsystem photo:
 

![bel](https://user-images.githubusercontent.com/46991241/56719056-9de28b80-675d-11e9-9ee7-031b80a6b6e3.PNG)
![sonar](https://user-images.githubusercontent.com/46991241/56719065-a0dd7c00-675d-11e9-843e-d3cfffc92c85.PNG)



