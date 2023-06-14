# 7.1 Motor selection 
## Motor selection for claw 
* Volume of claw = 13.890 cm^3
* Density of acrylic sheet=1.185 g/cm^3
* Mass of claw = (13.890*1.185) = 16.365 g 
* Mass of object = 100 g
* Total mass = 100+16.365 = 116.365 g
* Motor shaft length = 3 cm
* Force = (116.365 *10^(-3) *9.18) = 1.1415 N
* Torque = 1.1415 * 3 * 10^(-2) = 0.0342 Nm = 0.34925 kg cm 
* Factor of safety (FOS) = 1.5
* Torque after multiplying with FOS = 0.524 kg cm

Motor selected is Tower pro SG-90 at 4.8 V 

## Motor selection for claw pitch
* Volume = 19.873cm^3
* Density of acrylic sheet=1.185 g/cm^3
* Mass = (19.873*1.185) = 23.55 g 
* Mass of object and motor = 110 g
* Total mass = 110+23.55 = 133.55 g
* Motor shaft length = 3.5 cm
* Force = (133.55 *10^(-3) *9.18) = 1.310 N
* Torque = 1.310 * 3.5 * 10^(-2) = 0.0.04584 Nm = 0.4676 kg cm 
* Factor of safety (FOS) = 1.5
* Torque after multiplying with FOS = 0.7015 kg cm

Motor selected is Tower pro SG-90 at 4.8 V 

## Motor selection for elbow part 
* Volume = 31.722 cm^3
* Density of acrylic sheet=1.185 g/cm^3
* Mass = (31.722*1.185) = 37.60 g 
* Mass of object and motors  = 120 g
* Total mass = 120+37.6 = 157.6 g
* Motor shaft length = 13.3 cm
* Force = (157.6 *10^(-3) *9.18) = 1.546 N
* Torque = 1.546 * 13.3 * 10^(-2) = 0.2056 Nm = 2.097 kg cm 
* Factor of safety (FOS) = 1.5
* Torque after multiplying with FOS = 3.15 kg cm

Motor selected is Tower pro SG-5010 at 4.8 V 

## Motor selection for shoulder part 
* Volume = 53.1 cm^3
* Density of acrylic sheet=1.185 g/cm^3
* Mass = (53.1*1.185) = 62.9235 g 
* Mass of object and motors  = 160 g
* Total mass = 160+62.9235+196.476 = 457 g
* Motor shaft length = 15 cm
* Force = (457 *10^(-3) *9.18) = 4.483 N
* Torque = 4.483 * 15 * 10^(-2) = 0.672 Nm = 6.86 kg cm 
* Factor of safety (FOS) = 1.5
* Torque after multiplying with FOS = 10.28 kg cm

Motor selected is Tower pro MG995 at 6.6 V 

## Motor selection for shoulder part 
* Volume = 584.142 cm^3
* Density of acrylic sheet=1.185 g/cm^3
* Mass of acrylic sheet = (584.142*1.185) = 692.208 g 
* Volume of foam plate = 113.490 cm^3
* Density of foam sheet = 1 g/cm^3
* Mass of foam plate = 113.490 g
* Mass of object and motors  = 215 g
* Total mass = 629.208+113.490+215 = 1020.69 g
* Radius of base plate = 6 cm
* Force(without friction) = 10.01 N
* Force with friction = 1.001 N
* Torque = 1.001 * 6 * 10^(-2) = 0.067 Nm = 0.6127 kg cm 
* Factor of safety (FOS) = 1.5
* Torque after multiplying with FOS = 0.9192 kg cm

Motor selected is Nema 16 stepper motor  
## Adapter Selection
motor model | voltage | Stall current
------------|---------|--------------
Tower Pro SG 90 | 4.8 volt | 650 milliamps 
Tower Pro SG 90 | 4.8 volt| 650 milliamps
Tower Pro SG 5010 |4.8 volts |1200 milliamps
Tower Pro MG 995 | 6.6 volt| 1200 milliamps
Nema 16 | 6.6 volt| 500 milliamps
Arduino mega 2560| 5-12 volts|100 milliamps
Bluetooth module | 5 volt |20 milliamps
Ultrasonic sensor | 5 volt | 8 milliamps
Total current from 5V adapter=650mA+650mA+1200mA+100mA+20mA+8mA=2628mA
Total current from 12V adapter=