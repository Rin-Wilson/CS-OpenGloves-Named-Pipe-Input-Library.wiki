# Description
This struct contains all of the finger, button, and linear inputs that will be sent to the driver.
It's 120 bytes, as the driver requires.
```cs
[StructLayout(LayoutKind.Sequential)]
public unsafe struct InputData
{
    [MarshalAs(UnmanagedType.ByValArray, SizeConst = 20)]
    public float[] flexion;
    [MarshalAs(UnmanagedType.ByValArray, SizeConst = 5)]
    public float[] splay;
    public float joyX;
    public float joyY;
    [MarshalAs(UnmanagedType.I1)]
    public bool joyButton;
    [MarshalAs(UnmanagedType.I1)]
    public bool trgButton;
    [MarshalAs(UnmanagedType.I1)]
    public bool aButton;
    [MarshalAs(UnmanagedType.I1)]
    public bool bButton;
    [MarshalAs(UnmanagedType.I1)]
    public bool grab;
    [MarshalAs(UnmanagedType.I1)]
    public bool pinch;
    [MarshalAs(UnmanagedType.I1)]
    public bool menu;
    [MarshalAs(UnmanagedType.I1)]
    public bool calibrate;
    public float trgValue;
}
```
Note that ever boolean has the attribute `[MarshalAs(UnmanagedType.I1)]`. this is required to make them C-style 1 byte booleans. it's necessary to do this as the driver expects exactly 120 bytes. without this attribute each boolean is 4 bytes, making the total 144. 
with a 1 byte boolean, 0 is false, 1 is true. With a 4 byte boolean, 0 is false, and every other value is true.
# Properties
```cs
public unsafe struct InputData
{
    public float[] flexion;
    public float[] splay;
    public float joyX;
    public float joyY;
    public bool joyButton;
    public bool trgButton;
    public bool aButton;
    public bool bButton;
    public bool grab;
    public bool pinch;
    public bool menu;
    public bool calibrate;
    public float trgValue;
}
```
### float[] flexion
flexion is a 1d array of 20 floats. It represents the flex or bend of each finger joint.
* flexion[0] - flexion[3] represents the thumb joints
* flexion[4] - flexion[7] represents the index finger joints
* flexion[8] - flexion[11] represents the middle finger joints
* flexion[12] - flexion[15] represents the ring finger joints
* flexion[16] - flexion[19] represents the pinky finger joints

Float values range from 0 -> 1, with 0 being not bent at all and 1 being fully curled.
### float[] splay
splay is a 1d array of 5 floats. It represents how splayed the fingers are (left/right rotation).
* splay[0] is the splay of the thumb
* splay[1] is the splay of the index finger
* splay[2] is the splay of the middle finger
* splay[3] is the splay of the ring finger
* splay[4] is the splay of the pinky finger

float values range from -1 -> 1, with -1 being all the way to the left and 1 being all the way to the right.
### float joyX
joyX is a float value that represents the vertical (forward/backward) input of the controller/glove joystick.  
The value should range from -1 -> 1 with -1 being all the way back and 1 being all the way forward
### float joyY
joyY is a float value that represents the horizontal (left/right) input of the controller/glove joystick.  
The value should range from -1 -> 1 with -1 being all the way left and 1 being all the way right
### bool joyButton
joyButton is a bool that represents whether the joystick is pressed or not.
### bool trgButton
trgButton is a bool that represents whether the trigger is pressed or not.
### bool aButton
aButton is a bool that represents whether the a button is pressed or not.
### bool bButton
bButton is a bool that represents whether the b button is pressed or not (You get the drill at this point).
### bool grab
grab is a bool that represents grab input.  
I would recommend setting this to true when the fingers are curled past a certain point, or you could just have a dedicated grab button.
### bool pinch
pinch is a bool that represents grab input.  
Similarly to grab, you could trigger this with a specific gesture, or just have a dedicated button for it.
### bool menu
menu is a bool that represents the menu button on your controller/glove.
### bool calibrate
calibrate is a bool that represents a calibration button.  
This is for if you want a dedicated calibrate button on your controller to calibrate offsets.
### float trgValue
trgValue is a float that represents how far the trigger is pressed.  
The range of trgValue is 0 -> 1 with 0 being not pressed at all and 1 being pressed all the way.
# Constructors
## public InputData(float[] flexion, float[] splay, float joyX, float joyY, bool joyButton, bool trgButton, bool aButton, bool bButton, bool grab, bool pinch, bool menu, bool calibrate, float trgValue)  

quietly laughing to myself because this looks terrible in the docs.  
```cs
public InputData(float[] flexion, float[] splay, float joyX, float joyY, bool joyButton, bool trgButton, bool aButton, bool bButton, bool grab, bool pinch, bool menu, bool calibrate, float trgValue)
```
basically to break this one down, this is where you input the properties directly as their types.  
properties are explained above.
## public InputData(float[,] flexion, float[] splay, float joyX, float joyY, bool joyButton, bool trgButton, bool aButton, bool bButton, bool grab, bool pinch, bool menu, bool calibrate, float trgValue)  
again, these constructors genuinely look terrible in the docs but what can ya do.  
```cs
public InputData(float[,] flexion, float[] splay, float joyX, float joyY, bool joyButton, bool trgButton, bool aButton, bool bButton, bool grab, bool pinch, bool menu, bool calibrate, float trgValue)  
```
this constructor is mostly the same as the first constructor. The only difference is that instead of a 1d array for flexion, this one takes a 2d array.  
  
the 2d array is an array of 5 float arrays. each float array has 4 floats.  
each array represents a finger starting at the thumb, and each float represents a joint in that finger
* flexion[0] = thumb joints
* flexion[1] = index finger joints
* flexion[2] = middle finger joints
* flexion[3] = ring finger joints
* flexion[4] = pinky finger joints

an example 2d array that could be passed to this contructor:
```cs
float[,] flexion = new float[5, 4]  
            {  
                { 0f, 0f, 0f, 0f }, //thumb
                { 0f, 0f, 0f, 0f }, //index
                { 0f, 0f, 0f, 0f }, //middle
                { 0f, 0f, 0f, 0f }, //ring
                { 0f, 0f, 0f, 0f }  //pinky
            };  
```
## public InputData()  
Next to the other contructors this one looks really damn tame.  
```cs
public InputData()  
```
this is the default constructor. It just sets all bool values to false and all float values to 0.