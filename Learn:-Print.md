The `print` command tells the program to print something to the screen.
The **argument** is the thing that you want the program to print.
The argument must be surrounded by quotation or talking marks `"`.
For example, the following code will print the word `Hello` to the screen:

```
print "Hello"
```

`"Hello"` is the argument to `print`.

Without the quotation marks, this program will generate an error.

```
❌ print Hello
```

`print` can take 0, 1, 2 or more arguments. Each argument is printed _without_ the quotation marks.
Arguments are separated by a single space. After the last argument has been printed a new line or return will be printed.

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

## Code comments

Evy supports code comments, which are text that is ignored by the computer. Code comments are used to provide explanatory notes on code. To create a code comment, simply type two forward slashes `//`. Everything after the two forward slashes until the end of the line will be ignored by the computer.

Here is an example of code comments:

```evy
// This is a code comment.
print "Hello world" // Inline code comment.
```