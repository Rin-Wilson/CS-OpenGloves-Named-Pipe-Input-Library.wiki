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