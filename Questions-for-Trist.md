This is my first time writing anything substantial in Rust. The program is pretty small in scope, so I'm not concerned about eking out last bits of performance. I'm using this as an exercise so I can learn best coding practices for Rust.

I'll present my questions in the same order as the topics in the book.

## Data Types

I'm using a HashMap to store associations between controller buttons and keyboard keys (e.g Xbox's Start Button maps to the Esc Key). **Would I instead want to use a set since its impossible to associate multiple keyboard keys to the same controller button?**

Similar question for the radial keyboard data type: **I'm using a 2 dimensional vector to store keyboard keys, would I instead want to use an array since the size won't increase?**

**Would the answer to either of those change if I were de-serializing a config file to populate these data structures?**

## References and Borrowing

**Am I making full use of borrowing?**