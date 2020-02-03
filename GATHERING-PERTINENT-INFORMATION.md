### Gathering Pertinent Information

### Need Statement : 
Annapoorna catering services wants an automatic food catering bot for a wedding function due to shortage of labours.

The catering service is facing shortage of labours for serving food for a wedding function.The solution that it has come up for this problem is to replace the labours by automatic food catering bots. It is a preferred choice because bots can perform the serving activity effectively and there will be conservation of human energy/work.

### Existing solutions
* There are bots which can move from one place to another by carrying the food items.
* There are bots that use a robotic arm to collect the food and serve.
* There are food dispensers available



### Components and Sub components required
* Arduino UNO[*]

Arduino is a single-board microcontroller meant to make the application more accessible which are interactive objects and its surroundings. 

![](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcRJOJuapCPXU9dmId6jZqlrOG3K17fwF1XCZ__p0uawKETJGg3F)



Dispenser : A dispenser is an automatic machine or container which is designed to release a specific amount of something.
Example : Water dispenser 

![](https://i.ebayimg.com/images/g/OboAAOSw5ZpdVCEK/s-l400.jpg)

The dispenser can be freestanding on the ground, and taps water from an existing water line. The water is dispensed by the user by turning a knob or pressing a button, which sends a stream of water until the knob or button is released. The water is sent in an arched formation to make 


**Working mechanism of a vending machine:**[1]

![](https://cdn4.vectorstock.com/i/1000x1000/37/08/vending-machine-with-no-drinks-vector-13183708.jpg)

* Many small parts work together with the main computer to make the vending machine work properly.

* The keypad is used in the vending machine’s main input device which also acts as the home for its central computer. When you press a key combination on the pad, it tells the central computer what task it has to perform immediately.

* When a bill is used, it goes through a validator. A treadmill-like path pulls your bill through the optical scanners into the vending machine. Each optical scanner is a small camera that takes pictures of the bill. These pictures are then sent to the main computer, which runs a program looking for specific markers of worth and authenticity.

* Different coins affect the electromagnets differently due to their metal composition and thickness. This is how the vending machine figures out if you're using a quarter, dime, nickel, penny or even a plastic coin. Many newer vending machines also allow for purchase through credit card.

* The metal spirals that hold products in place are controlled by a motor, which turns the coils once the main computer has determined you've put in the correct amount of money and your selection has been entered. This allows for your product to drop to the bottom where you can finally retrieve it.

* At the bottom of the vending machine, a line of laser beams determines if your product has been released by the metal spirals. Each laser beam is paired with an electronic light sensor. When your product falls it breaks this path, telling the computer that it was a successful transaction.

* While most use metal spirals, vending machines that dispense beverages like coffee and tea must instead use plastic containers to house their products.

**working mechanism of robotic arm[2]**
![](https://cdn1.vectorstock.com/i/1000x1000/50/55/robotic-arm-set-vector-22775055.jpg)
* A typical robotic arm is made up of seven metal segments, joined by six joints. 
* The computer controls the robot by rotating individual step motors connected to each joint. stepper motors move in exact increments. This allows the computer to move the arm very precisely, repeating exactly the same movement over and over again.
* The robot uses motion sensors to make sure it moves just the right amount.
* The robotic arm's job is to move an end effector from place to place. The  outfit of robotic arms can be designed with different kinds of end effectors to perform suitable tasks. One common end effector is a simplified version of the hand, which can grasp and carry different objects.
* Robotic hands often have built-in pressure sensors that tell the computer how hard the robot is gripping a particular object. This keeps the robot from dropping or breaking whatever it's carrying.

       Table 1:Information collected by various sources
**SL.NO**|  **Components/Parts used**  |    Mechanism/ Working principle identified    |Link     
---------|-----------------------------|-----------------------------------------------|---------
1 | Arduino UNO | Programing the task to be performed |https://www.watelectronics.com/arduino-uno-board-tutorial-and-its-applications/ 
2 | motion sensor| Move the bot to right amount |  https://science.howstuffworks.com/robot2.htm
3 | keypad | Get input from user | https://electronics.howstuffworks.com/gadgets/other-gadgets/vending-machine-pictures.htm
4 | Electromagnets | Differentiate and identify coins inserted | https://electronics.howstuffworks.com/gadgets/other-gadgets/vending-machine-pictures.htm
5 | container/metal spirals | Store the food | http://www.madehow.com/Volume-7/Vending-Machine.html
6 | nuts and bolts | Join the parts together | https://www.edgefx.in/how-to-make-robotic-arm-along-working/
7 | stepper motor | Movement of the robotic arm in precise angular increaments. |  https://science.howstuffworks.com/robot2.htm
8 | buzzer | Indication after completion | https://electronics.howstuffworks.com/gadgets/other-gadgets/vending-machine-pictures.htm
9 | optical scanners | Scan the bill and check it's authenticity | https://electronics.howstuffworks.com/gadgets/other-gadgets/vending-machine-pictures.htm
10| connecting cables | Make electrical connections required | https://howtomechatronics.com/projects/diy-vending-machine-arduino-based-mechatronics-project/
11| pressure sensors | Keep the bot from dropping the item it is carrying |  https://science.howstuffworks.com/robot2.htm
### REFERENCES:
[*]  https://www.elprocus.com/arduino-basics-and-design/

[1]  https://electronics.howstuffworks.com/gadgets/other-gadgets/vending-machine-pictures.htm

[2]  https://science.howstuffworks.com/robot2.htm

 * http://www.madehow.com/Volume-7/Vending-Machine.html

 * https://clr.es/blog/en/components-for-vending-machines/

 * https://www.edgefx.in/how-to-make-robotic-arm-along-working/

 * https://www.norcalcompactors.net/how-conveyor-belts-work/

DIY PROJECT REFERENCE

 * https://howtomechatronics.com/projects/diy-vending-machine-arduino-based-mechatronics-project/