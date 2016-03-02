Welcome to the Team Phoenix's Code Wiki!

Overall Code Structure:
The main body of the code will be split into a large switch-case statement. We will then use case changes to maneuver through the sequential actions described below. 

1. Find beacon location  
  a) Call beaconlocation. findbeacons()  
     Action:  Sweeps servo from right to left ccw in 180 degree arc.  
     Returns: 2x180 element vector of boolean values  
              There are two beacon frequencies that are returned on the digital pins 5 and 6. If both digital pins return a
              high then the sensor is picking up a 1kHz signal and if only one pin is high then the system is picking up a
              5kHz signal.  
              0 means no IR detection  
              1 means IR detection  

2. Find bot orientation  
  a) Call function findBotOrientation (2x180 uint)  
     Computes: current robot heading (A)  
               desired robot heading (B)  
     Returns:  number of degrees to turn ccw to achieve desired bot angle (c):"turn Angle"  

3. Rotate bot by turnAngle (int)  
4. Go until hit centerline with some moveForward() function  
5. Aligns with line while moving forward toward beacons  
6. Once timer expires, back up until at loading zone intersection  
7. Set park flag to true while clip sensor full (disables motion)  
8. Find beacon location -> find targets (2x180 uint)  
     similar to findBotOrientation, findTargets inputs the raw beacon location  

Zach's BeaconLocation Object:
Class defined functions:
* .getInfo() returns a 2 x 180 array of boolean values
* .findBeacons() returns void. Sets ScanFlag = True.
* .clear() returns void. Sets BeaconLocation.valid = False
* .checkIfScanning() returns 1 if ScanFlag is true
* beaconUpkeep(uint timeX) is needed in main loop to carry out finding beacons without blocking code. This code will be called WITHIN case 1 in the switch-case statement in the loop.

