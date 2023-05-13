[Overview](https://github.com/foxygoat/evy/wiki) | 
[Previous](https://github.com/foxygoat/evy/wiki/Sequential-Execution) |
[Next](https://github.com/foxygoat/evy/wiki/Sequential-Execution:-drawing) |
[About](https://github.com/foxygoat/evy/wiki/About)

<details>
  <summary>Explanation: print</summary>

## The `print` instruction 

The `print` instruction tells the computer to print something to the screen.
The **argument** is the thing that you want the computer to print.
The argument must be surrounded by quotation or talking marks `"`.
For example, the following code will print the word `Hello` to the screen:

```
print "Hello"
```

`"Hello"` is the argument to `print`.

Without the quotation marks the program will error:

```
❌ print Hello
```

`print` can take 0, 1, 2 or more arguments. Each argument is printed _without_ the quotation marks.
Arguments are separated by a space. After the last argument has been printed a new line or return will be printed.

The following program
```
print "1" "2" "3"
print "look at me"
```
creates the output
```
1 2 3
look at me
```
</details>

## Q1

What does this program output?

```evy
print "hello"
```

Chose one correct answer:

- [ ]  A:

    ```
    "hello"
    ```
- [ ]  B:

    ```
    hello
    ```
- [ ]  C:

    ```
    print hello
    ```
- [ ]  D:

    ```
    print "hello"
    ```
- [ ] E: program errors
- [ ] F: none of the above

<details>
  <summary>Solution</summary>
  B
</details>

## Q2

What does this program output?

```evy
print "2"
print "1"
```

Chose one correct answer:

- [ ]  A:

    ```
    1
    2
    ```
- [ ] B:

    ```
    2
    1
    ```
- [ ] C:

    ```
    "1"
    "2"
    ```
- [ ] D:

    ```
    "2"
    "1"
    ```
- [ ] E: program errors
- [ ] F: none of the above

<details>
  <summary>Solution</summary>
  B
</details>

## Q3.a

What does this program output?

```evy
print "1" "2"
print "3"
```

Chose one correct answer:

- [ ] A:

    ```
    1
    2
    3
    ```
- [ ] B:

    ```
    12
    3
    ```
- [ ] C:

    ```
    1 2
    3
    ```
- [ ] D:

    ```
    "1" "2"
    "3"
    ```
- [ ] E:

    ```
    "1" "2" "3"
    ```
- [ ] F:

    ```
    1 2 3
    ```

<details>
  <summary>Solution</summary>
  C
</details>

## Q3.1

What does this program output?

```evy
print "x"
print "y" "z"
```

Chose one correct answer:

- [ ] A:

    ```
    x
    y z
    ```
- [ ] B:

    ```
    x
    yz
    ```
- [ ] C:

    ```
    x y z
    ```
- [ ] D:

    ```
    "x"
    "y" "z"
    ```
- [ ] E:

    ```
    "x" "y" "z"
    ```

<details>
  <summary>Solution</summary>
  A
</details>

## Q4.1

Which program creates the following output?

```
(● _ ●)
```

Chose two correct answer:

- [ ] A:

    ```
    print "(●" "_" "●)"
    ```
- [ ] B:

    ```
    print "(●"
    print "_" 
    print "●)"
    ```
- [ ] C:

    ```
    print "(●_●)"
    ```
- [ ] D:

    ```
    print "(● _ ●)"
    ```

<details>
  <summary>Solution</summary>
  A,D
</details>

## Q4.2

Which program creates the following output?

```
  *
 * *
* * *
```

Chose two correct answer:

- [ ] A:

    ```
    print "*"
    print "* *"
    print "* * *"
    ```
- [ ] B:

    ```
    print "  *"
    print " * *"
    print "* * *"
    ```
- [ ] C:

    ```
    print "  *" " * *" "* * *"
    ```
- [ ] D:

    ```
    print "  *"
    print " *" "*"
    print "*" "*" "*"
    ```

<details>
  <summary>Solution</summary>
  B,D
</details>

## Q5.1

What does this program output

```
print "Say 'hello'" "twice."
```

Enter output:
```

```

<details>
  <summary>Solution</summary>

```
Say 'hello' twice.
```
</details>

## Q5.2

What does this program output

```
print "Say 'bye'."
print "Then leave."
```

Enter output:
```

```

<details>
  <summary>Solution</summary>

```
Say 'bye'.
Then leave.
```
</details>

## Q6.1

Write a program that prints

```
1 2 3
4 5 6
```

Enter code:
```evy

```

<details>
  <summary>Sample solution</summary>

```evy
print "1 2 3"
print "4 5 6"
```
</details>

## Q6.2

Write a program that prints

```evy
a b
c d
e F
```

Enter code:
```evy

```

<details>
  <summary>Sample solution</summary>

```evy
print "a b"
print "c d"
print "e F"
```
</details>

## Q7

Write a program that prints

```
print 1 2 3
print 4 5 6
```

Enter code:
```evy

```

<details>
  <summary>Sample solution</summary>

```evy
print "print 1 2 3"
print "print 4 5 6"
```
</details>
