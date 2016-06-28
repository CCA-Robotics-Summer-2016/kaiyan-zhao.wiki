Originally, for final, I want to make a parrot robot that mimic what an actual parrot do. It will record human voice and alter the voice to a different pitch and play the records. It will starts to record when the pressure sensor senses pressure and it can save up to 5 voices and play the voice randomly.
But I realize I couldn't done all these within the short amount of the time left, so I change my mind and going to make a robot that applies what I learned from this class.

Now, I want to make a robot that avoids obstacles and senses the light and indicates light condition through 10 LED light.

I started making the box first. I laser cut acrylic and made a transparent box. And I also spent a lot of time assemble the pieces together. I want people can see what's going on inside the box so I choose to use clear acrylic.

As I was working on the robot, there are few problems happened:

-After I upload code to the Arduino, my wheels don't turns. So I checked all my pins, but they are put onto breadboard correctly. I double checked the code, pwm pins, and I don't know what happened, the wheels start to turn. I didn't change anything.

-However, although the wheels start to turn, they are not moving the entire robot. I have to left the robot up to see the wheels turn. So I start to wonder whether I give the enough power or not. Then I added the second 9V battery. The wheels still turns in a very slow speed, not enough power to make the entire robot go. I checked the connections again to make sure and found nothing wrong. I changed some of the pins to see difference, but still not working well. Then, I decide to hold this problem for now, and check other functions.

-Since I couldn't get the robot to run, I observe the wheels for a while to see anything unusual. When there are obstacles on the right, the left wheel runs; when there are obstacles on the left, the right wheel runs. When I set the robot to go straight, I discover that the two wheels are running toward the opposite direction. So I switch the positive and negative pins in the left wheel, and nothing else went wrong.

-I add the LED and LDR to the breadboard and the the code for them. But since I didn't have the wires welded together, I couldn't see the results. So I open the serial monitor to check if the LDR is receiving data. It does. Then I go ahead to change the light source to measure the lightest light condition and darkest condition and rank them into 5 level. But I have to wait after I put the connection together to see if this function works or not.

-Back to the problem that my wheels doesn't go strong enough to get the robot run, I change the enable pins to 5v, and connect the 9v battery separately. It finally goes a little bit, but still not very satisfy. Here is a video clip of it.【[Link 1](https://www.youtube.com/watch?v=r5KDPdY0Xbk)】

-Today morning, I go to the lab and ask lab monitor for a new battery since I doubt my 9v battery doesn't have much power left. And here is a video clip of what's changed.【[Link 2](https://www.youtube.com/watch?v=n-OpVSBNLQg)】Obviously, there output is too much, the robot runs too fast, so I change it back to 3/5 power.

-I also found that the Ultrasonic distance measuring sensor can not see small object like table leg, or my leg. So I increase the detected angle from 5 angle to 7 angle.  Three left and three right and one front. I feel it does increase the sensitivity and performs better.


Final code → 【[Link 3](https://github.com/CCA-Robotics-Summer-2016/kaiyan-zhao/blob/master/Arduino_Final_Robot_Jun_27.ino)】.
Final perform video → 【[Link 4](https://www.youtube.com/watch?v=FTKGVndOiKc)】.






