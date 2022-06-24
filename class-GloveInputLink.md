# Constructor
## public GloveInputLink(Handness handness)
```cs
public GloveInputLink(Handness handness)
```
Handness is an enum that can either be right or left. this determines what hand the GloveInputLink will write to/control  

Example use:  
```cs
GloveInputLink leftInputLink = new GloveInputLink(GloveInputLink.Handness.Left); //creates a GloveInputLink object that controls the left hand.
```
# Methods
## public enum Handness
I honestly don't think an enum should be in the methods section but it's the only enum and Idk where else to put it so it goes here.  
This enum can either be `Right` or `Left`. It is used to tell the GloveInputLink object what hand to write to.
```cs
public enum Handness
{
    Left,
    Right
}
```
## public void Relax()
```cs
public void Relax()
```
This method writes default values to the hand. Every float is set to 0 and every bool is set to false.
This will "unpress" every button as well as return the hand to the default pose.
## public void Write(InputData input)
```cs
public void Write(InputData input)
```
The `Write()` method takes an InputData struct as a parameter. This is the method you use to actually send inputs to the driver.
It writes `input` to the named pipe.