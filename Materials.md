Here is a list of materials used for our prototype robot.

* Raspberry Pi
* ReSpeaker Mic Array v2.0
* Arduino
* Raspberry pi Camera
* Standoff Kit
* Pan-Tilt Kit
* Robot base
* DC Motors
* DC Motor Breakout board
* Mini Speaker
* Battery
* USB Cables
* Breadboards

We've also used ABS Plastic sheet to build on top of the Robot base mentioned in the list.

When assembling the robot, you would need materials not mentioned in the list above such as soldering iron, drills, screws, etc. 


### Choosing the right Raspberry Pi
With many choices to choose from, we chose to go with RPI 3 B+. There was a noticeable difference between the performance of RPI 2B from our first prototype and 3 B+. I would recommend you to pick the latest one if possible.

### Choosing a microphone
We decided to go with ReSpeaker Mic Array v2.0 since it delivered good audio quality and many hardware features like beamforming, noise cancellation, etc. You can choose to go with the cheaper ReSpeaker 4mic hat or other microphones but may need to implement extra software features for it to work properly.

### Choosing Arduino
The original Arduino is great and has many guide but can sometimes lack in performance and variety in pins. We decided to go with Teensy 3.2 in our prototype. (Be aware that Teensy 3.2 is not 5v compatible).

### Choosing Battery
Without proper electrical knowledge, choosing the battery could be difficult. Whatever you choose, just make sure it can handle both RPI and its motors.

