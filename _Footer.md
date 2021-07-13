**Motor sizing**

1.**Types of motor required- DC motor for wiper and Servo motor for linear up-down motion**

2.**Torque calculation for DC motor**- 

Roller Diameter-30mm, length-450 mm= 0.45 m, material-Plastic
g= 10, D= 30 mm= 0.03 m
        
 **Load Torque required by a wheel**:
 TL=(m*g*D)/2 	

**Mass ‘m’=Density * volume**
                 
**Volume** = (pi*r2*h) = 3.142*(0.015)2*0.45= 3.18 x 104 m3 
                 
**Density** =0.92 g/cm3 or 920 kg/cm3
                 
=>**Mass ‘m’**= 0.292 kg
           
So, **Torque TL**= (0.292*10*0.03)/2= 0.0438 N-m
            
**Factor of Safety (FOS) = 1.5**
            
**Total torque with FOS **= 1.5*0.0438
                                  = 0.0657 N-m
                                T = 0.669 kg-cm
           
**CONCLUSION**- 

DC Motor requirements are,
            Rated RPM @ 12V=   150 rpm
            Rated Torque in kg-cm at 12V = 0.8 kg-cm   

3.**Torque calculation for Servo motor-**

Motor box made out of aluminum sheet of 1.5 mm thickness, dimensions= 30mm×20mm×20mm=> 3 cm X 2cm X 2cm
Diameter of each pulley 45 mm=> 0.045m (plastic).
Density of aluminum is 0.0027kg/cm3

**Mass ‘m’= Density * volume**  
        = 0.0027*3*2*2 
        = 0.0324 kg
 
**External applied force FA**,
 FA =m*g
   	     = 0.0324*10
                = 0.324 N

**Load Torque TL**
     	  TL= (FxD)/2η
                = (0.324*0.045)/2*0.9
                = 0.0081 N-m
 
**Total torque with FOS**= 1.5*0.0081
                                          = 0.0121 N-m
                                          = 0.1233 kg-cm

**Conclusion**

Model selected is Tower Pro SG-90 (as Total torque with FOS is 0.1233 kg-cm).
Stall torque for Tower Pro SG-90 @4.8V is 1.2 kg-cm and @6.6V is 1.6 kg-cm.


