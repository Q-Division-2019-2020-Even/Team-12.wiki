`#include <Servo.h>`<br>

`Servo myservo; `<br>
`Servo MyServo;// create servo object to control cutter`<br>
`// twelve servo objects can be created on most boards`<br>
`int check;`<br>
`int pos = 0; `<br>
`char incomingByte = 0;`<br>
`int NoOfReels = 0;`<br>
`int reelCount = 0;`<br>
`void setup() {`<br>
   `pinMode(7, OUTPUT);//connect led to pin 7`<br>
   `myservo.attach(9);  // attaches the servo on pin 9 to the servo object`<br>
   `MyServo.attach(4);`<br>
   `pinMode(12, OUTPUT);//attach dc motor to pin 12`<br>
   `Serial.begin(9600);`<br>
`}`<br>

`void loop()`<br>
`{`<br>
  
  
  `if(Serial.available()>0)`<br>
  `{`<br>
    `Serial.println("Enter ReelCount");`<br>
     `incomingByte = Serial.read();`<br>
     `NoOfReels = incomingByte - '0';`<br>
    `Serial.println("Entered NoOfReels is : ");`<br>
    `Serial.println(NoOfReels)`;<br>

      do
    {
    	
    	digitalWrite(7,1);
    	digitalWrite(12,1);
   
  		check = digitalRead(12);

  		MyServo.write(0);
   
    	while(digitalRead(12) == 1)
 		{
   			for(int times = 0; times <5; times++)
            {
              	
              for (pos = 0; pos <= 50; pos += 3)
              { 
 
   				myservo.write(pos);              
    			delay(15);                      
  			  }
  			  for (pos = 50; pos >= 0; pos -= 3)
  			  { 
    			myservo.write(pos);              
    			delay(15);                     
  			  }
              
            }
          
          
            
      		digitalWrite(12,0);
  			digitalWrite(7,0);
 
   			if(digitalRead(12) == 0)
  			{
   				for(int p = 0; p<360; p+=3)
   				{
     				MyServo.write(p);
     				delay(15);
   				}
    
  			}
  
     
   		}//while end
 
        reelCount+=1;
    	
      	
    }while(reelCount<NoOfReels);
    
  
    
    if(reelCount == NoOfReels)			
    	Serial.print("DONE!!!!!");
   

  }
}
    