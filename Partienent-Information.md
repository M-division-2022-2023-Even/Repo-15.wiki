# Partienent Information 1

## DIY color sorter

We’re going to make a DIY color sorter that can tell black from white using an IR sensor. All you need to make this project is evive, an IR sensor, some wheels, DC motors, servomotor, jumper cables, some colored papers, and lots of DIYing!
     The conveyor belt support will the pulley that will be our motors and wheels and some other components which we will discuss in the latter part of the project. Take a piece of cardboard whose length is almost the length of the conveyor belt, this will be the support plate of our color sorting machine.
Now, we need to attach the pulley that will make the conveyor of the color sorter move. The ultimate duo of dual shaft DC motor and the wheel will be acting-pulley in our case.
Pierce two holes at both the horizontal ends of the support plate. The hole should be of the size of the shaft of the DC Motor.
    the DC motor into these holes and fix it using the hot glue.
Before we add the other partner, we need to make it a bit rough so that it can have a grip of the conveyer belt.

Make grips on both the wheels using a hot glue gun.
Once he is trained well, attach them to their partners i.e the DC Motor shafts.
Bring out evive, our brain, the Arduino embedded platform, or the all-in-one electronics prototyping lab.
Attach the IR Sensor sensor to it by connecting: the VCC of the sensor to +5V of evive, GND of the sensor to the GND of evive and the Signal Pin to the Digital Pin 2 of evive.
Once done, switch ON the evive. As we need to debug the IR Sensor, select Pin State Monitor from the firmware menu. 
Pin State Monitor helps to check the status of both analog and digital pin. If your sensor is working perfectly fine, the number corresponding to Pin 2 will change to 0 when you bring white sheet next to the sensor and 1 if it far away or it is a black paper.
Now, all the components are added, it’s time to bring in the conveyer belt. Cut the colored chart paper whose length needs to be little more than the double the width of the support plate.

Bring the two ends of the conveyor belts closer and glue them together using double-sided tape and wrap it around the pulley as shown.
![no image](https://user-images.githubusercontent.com/130945886/235724518-202fe4b3-fdc4-47c7-958f-b79a2ddf05c0.png)

[https://www.youtube.com/watch?v=Jx78N6Wz-50&t=3s](https://www.youtube.com/watch?v=Jx78N6Wz-50&t=3s)



# pertinent information 2
## DIY ARDUINO COLOR SORTER
Design
All we need for this [Arduino project](https://howtomechatronics.com/arduino-projects/) is one color sensor (TCS3200) and two hobbyist servo motors, which makes this project quite simple but yet very fun to build it. In the first place, using the Solidworks 3D modeling software I made the design of the color sorter and here’s its working principle:


Initially, the colored skittles which are held in the charger drop into the platform attached on the top servo motor.
Then the servo motor rotates and brings the skittle to the color sensor which detects its color.
After that the bottom servo motor rotates to the particular position and then the top servo motor rotates again till the skittle drop into the guide rail.
Here you can download the 3D model, as well as, the drawings with all dimensions needed for building this Arduino project.


Building the Arduino Color Sorter
The material that I used for this project is a 3 mm tick fiberboard. I redraw the parts on the fiberboard according to the drawings and using a small hand saw cut all the parts to size.

Color-Sorter-Fiberboard-parts
Once I got all the parts ready, I started assembling them. First I assembled the outer parts using a glue gun.

Color Sorter Assembling
Then using all-purpose glue I glued the two servo motors on their platforms and attached them to the assembly.

After that again using a glue I attached the guide rail on the bottom servo motor as well as the support and the platform needed for the top servo motor.


Color Sorting Machine Servo Motors
Next, I inserted a switch and a power jack for powering the Arduino with a 5V adapter and on the third platform I inserted the color sensor.

Color Sorting Machine TCS3200 Color Sensor
I connected the components together according to the following circuit schematics.
Then using a transparent plastic bottle I made the charger and together with the top part glued it to assembly and finished the project.

Arduino Color Sorter Project

![image](https://user-images.githubusercontent.com/131227359/235744918-01f30b31-44de-4e2a-a22d-5c5ce1600c2c.png)
![image](https://user-images.githubusercontent.com/131227359/235745492-3653c19a-10ac-40bc-99da-b9ac62d7b816.png)


https://howtomechatronics.com/projects/arduino-color-sorter-project/#:~:text=Arduino%20Color%20Sorter%20Source%20Code&text=In%20the%20setup%20section%20we,read%20on%20the%20serial%20monitor.
