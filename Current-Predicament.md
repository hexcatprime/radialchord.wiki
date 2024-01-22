# Keybinding Deserialization
I have my keybindings in a toml file. They are subdivided into tables based on Chord parentage. When deserialized, the values in the key-value pair become Strings. I can successfully read them and print to screen, but this deserialization process complicates the rest of the code.

In a previous wiki post, I elected to use chars over Strings in my implementation. Ultimately, this is unimportant if I can't deserialize the data into a type of my choosing. Ideally, I would convert the values into the enum enigo:Key, which would simplify the simulated keyboard part of this project. I should be able to do this; I read through Enigo's source code and enum Key derives an implementation for serde's Deserialize.

I suspect it's an issue with how I'm structuring my toml file. I like the tables because I think it'll let me programmatically assign Chords to Zones, but it complicates things. If I were limiting the amount of Chords and amount of Notes in a Chord, I would hard code the values or even make a struct to support everything. Right now, I'm depending entirely on the generated map for structure.

There is hope, Once I eventually deserialize the values as Keys, I will be able to iterate over the map and assign the values dynamically.

## Move on
I think I need to drop the dynamic approach for now and save it for a future release. swapping the keybinds around isn't an issue, just the open endedness is a problem. I don't even have the means to support the spiraling behavior that would implement it.