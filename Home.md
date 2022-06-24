# Example program:
```cs
using GloveInputLib;

public class Program
{
    static void Main(string[] args)
    {
        //Creates a GloveInputLink object set to write to the left hand
        GloveInputLink inputLink = new GloveInputLink(GloveInputLink.Handness.Left);

        //creates a 1d float array of size 20 for the finger inputs
        //first 4 floats are thumb joints, next 4 floats are index joints, and so on.
        //in this example every joint is set to 1, so the hand will be closed entirely.
        float[] flextion = new float[20]{1f, 1f, 1f, 1f, 1f, 1f, 1f, 1f, 1f, 1f, 1f, 1f, 1f, 1f, 1f, 1f, 1f, 1f, 1f, 1f };

        //creates 1d float array of size 5 for splay inputs
        float[] splay = new float[5] { 0f, 0f, 0f, 0f, 0f };

        //creates two floats for joystick input
        float joyX = 0f;
        float joyY = 0f;

        //creates bool variables for all buttons
        bool joyButton = false;
        bool trgButton = false;
        bool aButton = false;
        bool bButton = false;
        bool grab = false;
        bool pinch = false;
        bool menu = false;
        bool calibrate = false;

        //creates float variable for how far the trigger is pressed
        float trgValue = 0f;

        //creates InputData input using all the values created above.
        InputData input = new InputData(
            flextion,
            splay,
            joyX,
            joyY,
            joyButton,
            trgButton,
            aButton,
            bButton,
            grab,
            pinch,
            menu,
            calibrate,
            trgValue
        );
            
        //Writes to the hand using input created above.
        inputLink.Write(input);
    }
}
```
