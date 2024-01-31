This is my first time writing anything substantial in Rust. The program is pretty small in scope, so I'm not concerned about eking out last bits of performance. I'm using this as an exercise so I can learn best coding practices for Rust.

I'll present my questions in the same order as the topics in the book.

## Data Types

I'm using a HashMap to store associations between controller buttons and keyboard keys (e.g Xbox's Start Button maps to the Esc Key). Would I instead want to use a set since its impossible to associate multiple keyboard keys to the same controller button?

Similar question for the radial keyboard data type: I'm using a 2 dimensional vector to store keyboard keys, would I instead want to use an array since the size won't increase?

Would the answer to either of those change if I were de-serializing a config file to populate these data structures?

## References and Borrowing

Am I making full use of borrowing? I would only use references when the compiler would get mad at me. I'm wondering if there are other circumstances where I would want to pass by reference that the compiler didn't pick up on.

## Structs

This program mimics how I would implement this in Java, by creating two joystick "objects". Is this the most idiomatic way to approach this problem?

## Enums

Prior to substituting left click and right click for function buttons, I had a "combo" enum with two variants (enigo::key, and enigo::mousebutton). This enum was going to be the value in my hashmap, but it didn't work. Is there another way to signal that an input could be one of two types?

## Error Handling

I unwrap() when I try_from() interpreting the hashmap's value as a keyboard key. Is there a way to avoid doing this, perhaps some kind of error handling during hashmap generation?

## Traits

Earlier in my commit history I had functioning de-serialization. I could only get it to convert JSON into a string. Parsing JSON to HashMap<Button, Key> or Vec<Vec<Key>> didn't work because gilrs::Button or enigo::Key didn't implement Deserialize<_'de> or something to that effect. I tried to override it with #[derive (Deserialize)], only to find out that Deserialize and Deserialize<_'de> are two different things. How do I de-serialize with external types?

## Iterators and Closures

I'm unfamiliar with these concepts, did they have any use case in my application?

# General Advice

I'd like to hear if you have any general advice about the implementation of this project or the project itself.

### Some features I'd like to implement later:
- config file for key customization/ mouse and deadzone sensitivity/ handedness
- GUI for key selection
- "cancel" button which will allow user to release joystick without printing key
- neutral chord accessible when stick_chord is inactive
- controller rumble for feedback

> [!WARNING]
> I have an existing bug I'd like help fixing. Right now, the mouse position only updates when there's a new event from the controller. The mouse stalls when the user moves the joystick to an extreme and keeps it in the same position. Moving the mouse position logic outside of the event loop catapults the mouse to the corner of the screen since it updates every main loop. As of right now, I'm not sure how to make the mouse behavior predictable.  
