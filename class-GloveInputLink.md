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