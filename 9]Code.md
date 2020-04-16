`#include <Servo.h>`

`Servo myservo; `<br>
`Servo MyServo;`              &nbsp; &nbsp;   &nbsp;   &nbsp;       &nbsp; &nbsp;   &nbsp;   &nbsp;     // create servo object to control cutter<br> 
                                &nbsp; &nbsp;   &nbsp;   &nbsp;       &nbsp; &nbsp;   &nbsp;   &nbsp;        // twelve servo objects can be created on most boards<br> 

`int pos = 0; ` <br> 
`void setup()` { <br>
  ` pinMode(7, OUTPUT);`       &nbsp; &nbsp;   &nbsp;   &nbsp;      &nbsp; &nbsp;   &nbsp;   &nbsp;    //connect led to pin 7 <br>
   `myservo.attach(9); `         &nbsp; &nbsp;   &nbsp;   &nbsp;  &nbsp; &nbsp;   &nbsp;   &nbsp;    // attaches the servo on pin 9 to the servo object <br>   
` MyServo.attach(10);`<br>
 ` pinMode(8, OUTPUT); `         &nbsp; &nbsp;   &nbsp;   &nbsp;      &nbsp; &nbsp;   &nbsp;   &nbsp;  //attach dc motor to pin 8 <br> 
 ` Serial.begin(9600);`<br>
`}` <br> 

// the loop function runs over and over again forever <br> 
`void loop() {` <br> 
 ` for(int i=0;i<1000;i++)`
  `{`
    `digitalWrite(8, HIGH); `
    
  `for (pos = 0; pos <= 180; pos += 1) {`  &nbsp; &nbsp;   &nbsp;   &nbsp;   &nbsp; &nbsp;   &nbsp;   &nbsp;  // goes from 0 degrees to 180 degrees <br> 
    // in steps of 1 degree <br> 
    `MyServo.write(pos);   `            &nbsp; &nbsp;   &nbsp;   &nbsp;  &nbsp; &nbsp;   &nbsp;   &nbsp;   // tell servo to go to position in variable 'pos' <br> 
  `  delay(15);     `                  &nbsp; &nbsp;   &nbsp;   &nbsp;   &nbsp; &nbsp;   &nbsp;   &nbsp;   // waits 15ms for the servo to reach the position <br> 
`  }`
  `for (pos = 180; pos >= 0; pos -= 1) {`  &nbsp; &nbsp;   &nbsp;   &nbsp;  &nbsp; &nbsp;   &nbsp;   &nbsp;   // goes from 180 degrees to 0 degrees <br> 
  `  MyServo.write(pos);`             &nbsp; &nbsp;   &nbsp;   &nbsp;    &nbsp; &nbsp;   &nbsp;   &nbsp;   // tell servo to go to position in variable 'pos' <br> 
   ` delay(15);   `                    &nbsp; &nbsp;   &nbsp;   &nbsp;   &nbsp; &nbsp;   &nbsp;   &nbsp;   // waits 15ms for the servo to reach the position <br> 
  `}  ` <br> 
  `} ` <br> 

   `digitalWrite(LED_BUILTIN, HIGH); `  &nbsp; &nbsp;   &nbsp;   &nbsp;   &nbsp; &nbsp;   &nbsp;   &nbsp;   // turn the LED on (HIGH is the voltage level) <br> 
 ` delay(1000);  `                     &nbsp; &nbsp;   &nbsp;   &nbsp;   &nbsp; &nbsp;   &nbsp;   &nbsp;   // wait for a second <br> 
  `digitalWrite(LED_BUILTIN, LOW);  `  &nbsp; &nbsp;   &nbsp;   &nbsp;   &nbsp; &nbsp;   &nbsp;   &nbsp;   // turn the LED off by making the voltage LOW <br> 
`  delay(1000); ` <br> 

  
`  for (pos = 0; pos <= 180; pos += 1) { ` &nbsp; &nbsp;   &nbsp;   &nbsp;   &nbsp; &nbsp;   &nbsp;   &nbsp;  // goes from 0 degrees to 180 degrees <br> 
    // in steps of 1 degree <br> 
   ` myservo.write(pos); `             &nbsp; &nbsp;   &nbsp;   &nbsp;   &nbsp; &nbsp;   &nbsp;   &nbsp;   // tell servo to go to position in variable 'pos' <br> 
   ` delay(15);   `                    &nbsp; &nbsp;   &nbsp;   &nbsp;   &nbsp; &nbsp;   &nbsp;   &nbsp;   // waits 15ms for the servo to reach the position <br> 
`  }` <br> 
`  for (pos = 180; pos >= 0; pos -= 1) {`  &nbsp; &nbsp;   &nbsp;   &nbsp;   &nbsp; &nbsp;   &nbsp;   &nbsp;  // goes from 180 degrees to 0 degrees <br> 
   ` myservo.write(pos);  `           &nbsp; &nbsp;   &nbsp;   &nbsp;   &nbsp; &nbsp;   &nbsp;   &nbsp;    // tell servo to go to position in variable 'pos' <br> 
`    delay(15);`                      &nbsp; &nbsp;   &nbsp;   &nbsp;   &nbsp; &nbsp;   &nbsp;   &nbsp;    // waits 15ms for the servo to reach the position <br> 
 ` }` <br> 
                   
`}` <br> 