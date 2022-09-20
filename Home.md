# _**Welcome to the Suicide_scooter wiki!**_


Here you will find everything you´ll need to build such a dangerous toy for your own. I´m not responsible if you gonna kill yourself with it :-D

***

_**Material List:**_
- Printed Housing for the Handle
- Arduino Nano https://cutt.ly/gC3ZU4s
- 0,96" 128x64 OLED display (You have to adjust the Adress, if you buy the original Adafruit one!)  https://www.banggood.com/custlink/GKmcCJi8Bf
- 1 Pushbutton
- Thumbthrottle (since the original one is just a Button....) https://cutt.ly/BVhFjHu
- Resistors for the Voltagedivider 1,2K and 10K
- 2 Pulldown resistors for the Switches 100k
- Currentsensor SCT-013 (100A) https://cutt.ly/hC3ZhM8
- 2Ch Relay Module https://www.banggood.com/custlink/GKvrcp98AO
- 120A RedBrick ESC https://cutt.ly/dC3Lajt
- NTM Brushless motor
- A few metal Adaptors, to fit the Motor in the Scooter
- 3x 6S2P Liion 18650 Battery (or any kinda Battery you can find as long as it can handle the current and don´t exceed 6S)
- Servo Extension wires https://cutt.ly/CC3LIFR
- Printed Part for the Break/Rearlight assembly
- Printed Part for the Frontlight
- DC/DC Converter with 12V Output https://www.banggood.com/custlink/3GvJWCZ8Ap
- Some Capacitors to Buffer the Systemvoltages on the Arduino (to drive it smoother... otherwise it will react to every shit in the onboard voltage system!!)
- White LED Stripe or/and Power LED https://cutt.ly/AC3L4dA
- Red LED Stripe 12V https://cutt.ly/oC3LL3e
- Colored LED Stripe for the Underfloor lights (to make that scooter fanzy!!)
***

_**Assembly of the Controllerhardware:**_
![Schematic](https://github.com/Shortcircuitboards/Suicide_scooter/blob/main/images/Schem_Suicidescooter.jpg)
> A0 = Green wire of Thumbthrottle
 A1 = Brakecontact (NC Switch inside the brakelevel)   
 A2 = Voltagedivider    
 A3 = Currentsensor    
 A4 = SDA OLED    
 A5 = SCK OLED    
 D2 = Button for Light On/Off (NO)
 D5 = Signal pin of ESC        
 D9 = Output for relais Brakelight    
 D10= Output for relais for Front/Backlight    
 Red wire of ESC comes to 5V Pin   

***
_**Assembly of the Scooter:**_

First of all, get rid of all that trash wich we don´t need anymore, and unscrew the Motor Pulley (left-side winding!!! So turn clockwise to untigthen)
Disasemble the motor and protect it against the trash the magnets could collect during the work.

![Protected motor](https://github.com/Shortcircuitboards/Suicide_scooter/blob/main/images/motor_protected.jpg)

Use a angelgrinder to flat the motorshaft on one side, till the pulley fits on it. I used a c-ring and a spring-washer to fix it. The groving for the c-ring is cuttetd with an metal saw. You can also tighten it with a nut, but you have to cut the windings bevore grinding down the shaft.

![schablone](https://github.com/Shortcircuitboards/Suicide_scooter/blob/main/images/schablone.jpg)

![done](https://github.com/Shortcircuitboards/Suicide_scooter/blob/main/images/Motor_modded.jpg)

![assembled](https://github.com/Shortcircuitboards/Suicide_scooter/blob/main/images/Motor_assembled_side.jpg)

![assekmbled](https://github.com/Shortcircuitboards/Suicide_scooter/blob/main/images/Motor_assembled_side.jpg)

![Assembled 1](https://github.com/Shortcircuitboards/Suicide_scooter/blob/main/images/Motordetails_1.jpg)

![Assembled 2](https://github.com/Shortcircuitboards/Suicide_scooter/blob/main/images/Motordetails_2.jpg)

![Assembled 3](https://github.com/Shortcircuitboards/Suicide_scooter/blob/main/images/Motordetails_3.jpg)

![Assembled ](https://github.com/Shortcircuitboards/Suicide_scooter/blob/main/images/Motordetails_4.jpg)

Use some washers to straigthen out the motor position and align it to he rear pulley. At the end, it should look something aorund like this here:

![empty_done](https://github.com/Shortcircuitboards/Suicide_scooter/blob/main/images/Chassis_empty.jpg)

Next step is to wire up the ESC and the motor (check rotation direction bevor glueing all in....), put in the Batterys and wire up the Controller:
I used a old Networkkable for the wiring of the sensors, and all Connections from the lower side up to the controller.

![elektrik](https://github.com/Shortcircuitboards/Suicide_scooter/blob/main/images/Batteriewanne.jpg)

Use the STL files from the repro to print the Housing for the Controller and the OLED (if you want, you can also print the LED light and the Rearlight)

![Front](https://github.com/Shortcircuitboards/Suicide_scooter/blob/main/images/Scooter_done_front.jpg)

![side](https://github.com/Shortcircuitboards/Suicide_scooter/blob/main/images/Scooter_done_side.jpg)

![rear](https://github.com/Shortcircuitboards/Suicide_scooter/blob/main/images/scooter_rear.jpg)

***
_**Programming the ESC:**_

Just upload the esc_config.ino script to your assembled scooter, connect the Battery and switch it on. Wait till the screen shows you that it´s done (it will take up to 2 Minutes... The beeping is telling you what it´s doing), power everything off (disconnect the Battery) and Upload the normal Code --> Done :-)

If you want to change the code, or change different values for your own config, here is the documentation for that: https://cutt.ly/fC8wavK
***

_**Testing/Troubleshooting:**_

