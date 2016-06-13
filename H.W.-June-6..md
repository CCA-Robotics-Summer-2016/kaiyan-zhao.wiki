
## 【Video】
[https://www.youtube.com/watch?v=tcYu4bg54oY](https://www.youtube.com/watch?v=tcYu4bg54oY)

## 【Progress】- /Add LDR and make the robot a light seeking robot/
*  Only one motor spins

      √ checked the motor...
      √ checked the battery...
      √ checked the breadboard connection...
      √ checking the code, and found one of the motor was not included in.

*  The wheels are shaking instead of turning

      √ checked code...
      √ change to a different light source, and cover one LDR by hand.

*  Test Ultrasonic Distance Measuring Sensor

      - I watched youtube video ([Arduino Tutorial #6 - HC-SR04 Ultrasonic sensor](https://www.youtube.com/watch?v=PG2VhpkPqoA)), and it worked properly.

## 【Readings】
▪ All the readings explained very well at what does what, but how do you choose when to use what? How do you know the thing you want to measure is beyond the range of the sensor? Do you have to try each every time?
▪ Are these the smallest sensor? Are there other shape?



# H.W June 13
I add the LDR light sensor to the Arduino this week.
The problem I am having is  when I upload the code to the Arduino, it tells me to verify the code. It seems that somethings was not declare. I move the function to the top but it still not working.
I retyped command and double check everything, but still couldn't find what is wrong.

Errors:
`  distance = measureDistance();
`
`    goForward(100);`
