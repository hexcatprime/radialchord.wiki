# TOML
So the current plan is to create a table in toml with string variables representing the Notes in a Chord. Originally, each Note had it's own variable and the Chords were distinct tables. The new approach is banking on the existence of a method that will treat a string like a stack and pop a character off the top. If no such method exists I can just iterate through the string.

We'll see how this works out, If I experience performance issues doing it this way I may return to my original implementation

Arrays are also something to look into, but I don't really know the difference between a table and an array in TOML land.

> [!NOTE]
> I decided to go back to my original plan. It's more tedious to type everything out, but it makes de-serializing the data much simpler. Instead of implementing some logic to comb through the string, we de-serialize the toml and convert it to either a vector or a map. A vector might be simpler to deal with, as far as I know I can't iterate over keys in a map the same way I can in a vector.