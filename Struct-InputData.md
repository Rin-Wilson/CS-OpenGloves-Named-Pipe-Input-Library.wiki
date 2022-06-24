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
## float joyY
## bool joyButton
## bool trgButton
## bool aButton
## bool bButton
## bool grab
## bool pinch
## bool menu
## bool calibrate
## float trgValue