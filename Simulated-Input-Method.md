# Enigo
At this stage in the development (2024-01-18) I happened across [Enigo](enigo), which simulates keyboard events and mouse movements. It seems like a good idea to use this because I can eventually use this to support a virtual mouse down the development pipeline.
## Storing keystrokes
I was apprehenisive jumping into this project and programming something quick and dirty. It may work, but at the expense of my willingness to touch it in the future. I was originally going to represent each letter as a string and have the program type that in some way. Since they're strings maybe I could support some kind of macro system. Already I've made two mistakes.

### Data types
We have chars that are purpose built for representing single letters, why would I consider using strings instead? Maybe that's my inexperience as a programmer. This is akin to representing a phone numnber with an integer, yeah you could do it, but they're fundamentally different. 

> 3,050,000,000 is 100,000,000 less than 3,150,000,000; this is not true for (305)-000-000 and (315)-000-000. 
> (315) is 1,400 miles and a 21 hour drive difference from (305), from Syracuse to Miami.

This wasn't especially revelatory but is making me reconsider how I've implemented my vectors and degrees for the joystick input. They currently exist as 32-bit floats.

### Didn't read the documentation
As if the first point wasn't compelling enough to use chars in this implementation, reading the documentation certainly steered me in the right direction. Enigo has a [method](key) that simulates a key press and accepts a char as a parameter. This is advantageous over the string method because the string method didn't support entering shortcuts such as *Ctrl+A*  

[enigo]:https://docs.rs/enigo
[key]:https://docs.rs/enigo/latest/enigo/keycodes/enum.Key.html