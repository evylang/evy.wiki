[Overview](https://github.com/foxygoat/evy/wiki) | 
[Previous](https://github.com/foxygoat/evy/wiki/Sequential-Execution:-print) |
[Next](#) |
[About](https://github.com/foxygoat/evy/wiki/About)

<details>
  <summary>Explanation: drawing</summary>

## To be done
</details>

## Q1.1

Which drawing does this program create?

```evy
color "red"
move 50 50
circle 20
```

Chose one correct answer:

- [ ]  A:  
  ![reddot-a](https://github.com/foxygoat/evy/assets/1596871/f474edcf-7e03-44e6-8c1e-54f58c993622)
- [ ]  B:  
  ![reddot-b](https://github.com/foxygoat/evy/assets/1596871/ee4fa2fa-eb4a-436c-8592-879cfffe4109)
- [ ]  C:  
  ![reddot-c](https://github.com/foxygoat/evy/assets/1596871/2095c030-f518-4ccd-904a-a1284a339586)
- [ ]  D:  
  ![reddot-d](https://github.com/foxygoat/evy/assets/1596871/e07a8e13-cd46-44e6-b862-72f678f466e3)
- [ ]  E:  
  ![reddot-e](https://github.com/foxygoat/evy/assets/1596871/3f35f2cb-8861-416f-8747-ccc092914645)

<details>
  <summary>Solution</summary>
  D
</details>

## Q2.1

What does this program output?

```evy
clear "blue"
color "red"
move 50 50
rect 20 20
```

Chose one correct answer:

- [ ]  A:  
  ![red-rect-a](https://github.com/foxygoat/evy/assets/1596871/c8dc0c5f-be56-4487-bc5e-069d05f066df)
- [ ]  B:  
  ![red-rect-b](https://github.com/foxygoat/evy/assets/1596871/59ad8f42-bd95-4213-ab36-e4f20f8245e0)
- [ ]  C:  
  ![red-rect-c](https://github.com/foxygoat/evy/assets/1596871/e61e477b-8852-4a0d-9e90-67c3f4af63da)
- [ ]  D:  
  ![red-rect-d](https://github.com/foxygoat/evy/assets/1596871/98006702-9070-47f4-b0ae-2ab0a1fd4104)

<details>
  <summary>Solution</summary>
  B
</details>

## Q3.1

What does this program output?

```evy
clear "green"
color "white"
width 4
move 80 20
line 80 80
line 20 20
line 20 80
```

Chose one correct answer:

- [ ]  A:  
  ![lines-a](https://github.com/foxygoat/evy/assets/1596871/bcd584d9-95b3-4796-8087-a05c05a013de)
- [ ]  B:  
  ![lines-b](https://github.com/foxygoat/evy/assets/1596871/1540f2b1-61d2-46c5-9f8a-aa2809fbd7a3)
- [ ]  C:  
  ![lines-c](https://github.com/foxygoat/evy/assets/1596871/6f565621-f5c3-459d-b824-ff78a5b8bff5)
- [ ]  D:  
  ![lines-d](https://github.com/foxygoat/evy/assets/1596871/ece6bcf8-4fbe-424c-9cc7-b5f82fb4fb43)

<details>
  <summary>Solution</summary>
  C
</details>

## Q4.1

What does this program output?

```evy
clear "black"
width 4
move 20 80
color "red"
circle 10
color "white"
line 80 20
color "red"
circle 10
```

Chose one correct answer:

- [ ]  A:  
![lines-circle-a](https://github.com/foxygoat/evy/assets/1596871/7f7209be-f01a-4ddb-a249-bbaec80eb25f)
- [ ]  B:  
![lines-circle-b](https://github.com/foxygoat/evy/assets/1596871/4d73be9f-cab7-43d7-8f96-4e8aeb8832a9)
- [ ]  C:  
![lines-circle-c](https://github.com/foxygoat/evy/assets/1596871/22d6589f-086e-46df-a5c5-90e8b14d7ddf)
- [ ]  D:  
![lines-circle-d](https://github.com/foxygoat/evy/assets/1596871/0f6e1ceb-f8bc-4416-8754-7b7b48c458f6)
- [ ]  E:  
![lines-circle-e](https://github.com/foxygoat/evy/assets/1596871/62c539d6-3482-48ce-afc0-4e19f0479639)

<details>
  <summary>Solution</summary>
  A
</details>

## Q5.1

Consider the following program:

```evy
color "gold"
width 1
move 50 10
line 50 90

color "orange"
move 50 10
line 40 50
line 50 90
line 60 50
line 50 10

color "darkorange"
move 50 20
line 30 50
line 50 80
line 70 50
line 50 20

color "orangered"
move 50 30
line 20 50
line 50 70
line 80 50
line 50 30

color "red"
move 50 40
line 10 50
line 50 60
line 90 50
line 50 40

color "brown"
```
It is meant to create the following drawing:  
![star](https://github.com/foxygoat/evy/assets/1596871/6039ae2b-4f5c-4273-9956-2a047a3e0d89)

Sadly, the last two lines of the program got lost.  
Choose two correct ways to complete the program

- [ ]  A:  

    ```
    move 50 10
    line 50 90
    ```
- [ ]  B:  

    ```
    move 10 50
    line 50 90
    ```
- [ ]  C:  

    ```
    move 10 50
    line 90 50
    ```
- [ ]  D:  

    ```
    move 90 50
    line 10 50
    ```

<details>
  <summary>Solution</summary>
  C D
</details>

## Q6.1

Create the following drawing with colors `"black"`, `"red"` and `"yellow"` and a circle diameter of `40`.

![aaf](https://github.com/foxygoat/evy/assets/1596871/f87009ff-8903-49e4-ab74-20186b13c2c9)

Enter code:
```evy

```

<details>
  <summary>Sample solution</summary>

```evy
clear "black"
color "red"
rect 100 50
move 50 50
color "yellow"
circle 20
```
</details>

## Q7.1

Create the following drawing with colors `"black"` and `"aqua"` and a line width of `0.4`.  

![lines](https://github.com/foxygoat/evy/assets/1596871/394289ff-446a-4523-bd19-1a4f9a9c19d7)

There are 10 lines in total.

Enter code:
```evy

```

<details>
  <summary>Sample solution</summary>

```evy
clear "aqua"
width 0.4
line 10 100
move 0 10
line 20 100
move 0 20
line 30 100
move 0 30
line 40 100
move 0 40
line 50 100
move 0 50
line 60 100
move 0 60
line 70 100
move 0 70
line 80 100
move 0 80
line 90 100
move 0 90
line 100 100
```
</details>
