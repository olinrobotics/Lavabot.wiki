# Samwise Pre-drive Checklist

* Double check the vehicle to make sure all wires are plugged in properly. At minimum, your vehicle should have…

     1. Power from the battery to the Pixhawk flight controller and the Sabertooth motor controller
     2. A transceiver
     3. safety switch
     4. buzzer

* Check for loose components, especially near the motors and gear train.

* Shake the vehicle or turn it upside down to check if anything comes loose. Secure any loose and dangling wires/components.

* Turn on the controller, making sure that the left stick (throttle) is centered and down. Double check the screen to make sure you have selected the correct vehicle.

[My controller is complaining about flaps] (https://github.com/olinrobotics/Lavabot/wiki/Controller-Fixes)

![Controller Image 1] (https://github.com/olinrobotics/Lavabot/blob/master/images/Transmitter1.JPG?raw=true)

* Center both sticks

![Controller Image 2] (https://github.com/olinrobotics/Lavabot/blob/master/images/Transmitter2.JPG?raw=true)

* Plug in the vehicle’s battery. The light on the Pixhawk should flash, and the buzzer will play a sequence of notes.

* If you have telemetry equipment plugged into your Pixhawk, plug the paired telemetry unit into your computer’s USB port. If this is the first time you’re using this pair of telemetry radios on your computer, you will also have to install drivers.

* Select the COM port you’ll be using in the dropdown menu next to the Connect button, in the top right corner of Mission Planner. Then, click Connect.

* Your parameters will now load.

* Make sure your controller has been calibrated [here] (http://ardupilot.org/copter/docs/common-radio-control-calibration.html).

* Make sure your “flight” modes are set correctly, as shown [here](http://ardupilot.org/copter/docs/common-rc-transmitter-flight-mode-configuration.html).

* Your main mode should be Manual or Learning, with your secondary mode being Auto, and your tertiary mode being Hold.

Read more about control modes for ArduRover [here](http://ardupilot.org/rover/docs/rover-control-modes.html)

* If this is the vehicle’s maiden journey, or if it recently had a bad crash, recalibrate the accelerometers in the Pixhawk.

[How to calibrate the accelerometers](http://ardupilot.org/copter/docs/common-accelerometer-calibration.html)

* Double check that both controller sticks are centered and place the robot on the ground. Now press and hold the safety switch until it glows a solid red when you let go of it.

* Navigate to the “Actions” tab in the left hand menu. It should be the second tab in the window.

* Warn everyone that you’re arming the robot, then press the “Arm” button. The buzzer will play a long, low note, indicating that the robot is armed. The vehicle may now move unexpectedly, so be cautious when approaching it.

[My buzzer played two unhappy notes and didn’t arm](http://ardupilot.org/copter/docs/prearm_safety_check.html)