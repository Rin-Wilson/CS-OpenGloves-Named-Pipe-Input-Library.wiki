# Description
This struct contains all of the finger, button, and linear inputs that will be sent to the driver.
It's 120 bytes, as the driver requires.
# Properties
## float[] flexion
flexion is a 1d array of 20 floats. It represents the flex or bend of each finger joint.
* flexion[0] - flexion[3] represents the thumb joints
* flexion[4] - flexion[7] represents the index finger joints
* flexion[8] - flexion[11] represents the middle finger joints
* flexion[12] - flexion[15] represents the ring finger joints
* flexion[16] - flexion[19] represents the pinky finger joints

Float values range from 0 -> 1, with 0 being not bent at all and 1 being fully curled.
## float[] splay
splay is a 1d array of 5 floats. It represents how splayed the fingers are (left/right rotation).
* splay[0] is the splay of the thumb
* splay[1] is the splay of the index finger
* splay[2] is the splay of the middle finger
* splay[3] is the splay of the ring finger
* splay[4] is the splay of the pinky finger

float values range from -1 -> 1, with -1 being all the way to the left and 1 being all the way to the right.
## float joyX
joyX is a float value that represents the vertical (forward/backward) input of the controller/glove joystick.  
The value should range from -1 -> 1 with -1 being all the way back and 1 being all the way forward
## float joyY
joyY is a float value that represents the horizontal (left/right) input of the controller/glove joystick.  
The value should range from -1 -> 1 with -1 being all the way left and 1 being all the way right
## bool joyButton
joyButton is a bool that represents whether the joystick is pressed or not.
## bool trgButton
trgButton is a bool that represents whether the trigger is pressed or not.
## bool aButton
aButton is a bool that represents whether the a button is pressed or not.
## bool bButton
bButton is a bool that represents whether the b button is pressed or not (You get the drill at this point).
## bool grab
grab is a bool that represents grab input.  
I would recommend setting this to true when the fingers are curled past a certain point, or you could just have a dedicated grab button.
## bool pinch
pinch is a bool that represents grab input.  
Similarly to grab, you could trigger this with a specific gesture, or just have a dedicated button for it.
## bool menu
menu is a bool that represents the menu button on your controller/glove.
## bool calibrate
calibrate is a bool that represents a calibration button.  
This is for if you want a dedicated calibrate button on your controller to calibrate offsets.
## float trgValue
trgValue is a float that represents how far the trigger is pressed.  
The range of trgValue is 0 -> 1 with 0 being not pressed at all and 1 being pressed all the way.