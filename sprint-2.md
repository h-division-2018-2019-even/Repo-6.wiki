# seed sowing & watering 
### subsystem name: seed dispensing mechanism & watering 

### fabrication process:
The seed sowing subsystem has a seed selector which is made of acrylic sheets which drops the seed through the funnel into the ground. the seeds to the seed collector are given by the funnel fixed above the seed collector which supplies the seed to the seeds to the respective division of the seed selector the funnel is placed above the seed selector by the square pipe. The seed selector wheel is run by the 15 rpm dc motor which is connected through a two-channel relay & is connected to the Arduino and powered by the battery.
The watering system is obtained by using a container to store water & the 9v submersible pump which is used to pump out the water a water tank7*7*7 with one hole for the outlet of the water. the outlet pipe is extended till the end of the base that is chassis so that water can be sprinkled on the soil after the soil is covered.


### Integration aspect details :
* the seed selector wheel is fixed with the 15rpm motor with the help of 2 inch L clamp & 0.5 inch L clamp.
* the seed selector is placed few inches above the base.
* the first funnel above the seed selector of the seed sowing subsystem is made to stand with the support of the square pipe.
* The second funnel below seed selector of the seed sowing subsystem goes through a hole in the base of the bot so as to sow the seed.
* The water pipe of the watering subsystem goes till the end of the base to sprinkle the water.
* The seed sowing and watering operation work only when the movement sub-system is forward.
* foam sheet is used to cover all the sides of the water container so that the connection can b placed above it.

### code for this sprint:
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
### photo of the sprint built

![sprink](https://user-images.githubusercontent.com/46991241/56719288-12b5c580-675e-11e9-9a50-9b7db2744321.PNG)

![disp](https://user-images.githubusercontent.com/46991241/56719277-0d587b00-675e-11e9-967f-0ab368c29b30.PNG)
![seed container](https://user-images.githubusercontent.com/46991241/56719322-1ea18780-675e-11e9-91bb-c93a5b163472.PNG)