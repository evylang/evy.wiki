## Learning framework - the current plan

This wiki contains exercises as intended to be published on https://evy.dev for a novice, child or grown-up, to learn programming.

The exercises are mastery-based, meaning that you can try them as many times as you need to. However, to complete a unit, you must get all of the exercises correct. There are no grades.

The exercises are designed to build on each other gradually, so that you can learn without needing much extra explanation.

The user interface will change significantly to accommodate user accounts and progress tracking. 

### Exercise / Question taxonomy

Exercises build on top of each other and should be done in order. They are labeled Q1, Q2 etc. Alternatives to a question are suffixed, e.g.
Q1.1, Q1.2. This ensures that the same questions don't keep coming up and the student is presented with new challenges.

### Content structure

The structure of the learning framework draws inspiration from Khan Academy's Maths curriculum:
Courses contain units, units contain blocks, blocks contain exercises.
A course may have around a dozen units. Within a unit there

For example:
```
.
├── Course: Animations
├── Course: Algorithms and Data Structures
└── Course: Learn to Program
    ├── Unit: Sequential Instruction Execution
    ├── Unit: Variables and types
    ├── Unit: Flow control
    ├── Unit: Operators
    │   ├── Block: num arithmetic: +, -, *, /, % 
    │   │   ├── Exercise: Q1
    │   │   ├── Exercise: Q2
    │   │   ├── Exercise: Q3
    │   │   └── Exercise: Q4
    │   ├── Block: string concatenation, indexing, slicing
    │   ├── Quiz 1 (optional)
    │   ├── Block: bool: and or !
    │   ├── Block: comparison == <= >= < > != (num & string)
    │   ├── Block: operator precedence
    │   ├── Quiz 2 (optional)
    │   └── Unit Test
    ├── _Unit_: Factoring code
    └── _Unit_: Structuring data
```

A block consists of 4 or 7 questions/exercises. The block is "mastered" if all 4 or 7 questions have been answered correctly.
With 3 out of 4 or 5 out of 7 correct answers one can progress to the next quiz to "level up". Quizzes are not required if blocks have been answered perfectly.

At the end of the unit there is a unit test with around 10 to 20 questions, similar to the already answered question. 
The unit is mastered ("100%") when the unit test too is answered perfectly.

If the unit tests is done particularly poorly score is taken away from the corresponding unit.

Each block gets an individual mastery level, but a block is only fully mastered if the unit test of the unit the block belongs to has been answered 100% correct as well.  
Explanatory screenshot from Khanacademy:

<img width="773" alt="Screenshot 2023-05-13 at 11 31 32 AM" src="https://github.com/foxygoat/evy/assets/1596871/2d262125-7080-4e0a-943e-ac4152b13b74">

