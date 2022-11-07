# CW1 Assessment: Testing by Johnathan Barker

## Introduction
This wiki page can be copied and used as a template for the testing evidence required for the first CO452 Assessment 2022.
Please make sure it has ypur name at the top, and alter any of the content below.
Please remember if you do not show evidence of testing in this page then you will not get marks for any code that has not been tested.

## Song List App
This is a basic console application that will emulate the main features of a music streaming service such as Spotify or Apple Music. The basic application is able to store a list of song objects. Each song object can store the artist’s name, the song title and the current number of times the song has been played.  
  
## Main Features
The application has the following features:
1. Add a new song to the list of songs
2. Remove a new song from the list of songs
3. Print a list of all the songs stored


## Testing
Insert sufficient screen shots to illustrate that all the features work.

### Main Menu
![Menu Screenshot](https://github.com/Johnathnat/JavaApps/blob/main/images/Screenshot/Screenshot%202022-11-07%20125552.png)
## Print List
![Print List ss](https://github.com/Johnathnat/JavaApps/blob/main/images/Print%20List%20ss.png)
![Print List ss2](https://github.com/Johnathnat/JavaApps/blob/main/images/Print%20List%20ss%202.png)


## Add song Normal
![Add Song Screenshot 1](https://github.com/Johnathnat/JavaApps/blob/main/images/Screenshot%202022-11-07%20130721.png)
![Add Song Screenshot 2](https://github.com/Johnathnat/JavaApps/blob/main/images/Screenshot%202022-11-07%20130802.png)
## Add song Erroneous
![Add Song error Screenshot 1](https://github.com/Johnathnat/JavaApps/blob/main/images/RS%20error1.png)
![Add Song error Screenshot 2](https://github.com/Johnathnat/JavaApps/blob/main/images/RS%20error2.png)

## Remove song
![Remove Song ss 1](https://github.com/Johnathnat/JavaApps/blob/main/images/removesong.png)
![Remove Song ss 2] (https://github.com/Johnathnat/JavaApps/blob/main/images/Screenshot%202022-11-07%20131902.png)
## Remove song Erroneous
![Remove Song error ss 1](https://github.com/Johnathnat/JavaApps/blob/main/images/REmSOnG%20err1.png)
![Remove Song error ss 2](https://github.com/Johnathnat/JavaApps/blob/main/images/RS%20error2.png)


### Black Box Tests on Menu Choice

| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Menu Choice | choice = 1 | Add Song Called | Add Song called | ok |
| Menu Choice | choice = 2 | Delete Song Called | Delete Song called | ok |
| Menu Choice | choice = 3 | Print All Song Called | Print All called | ok Except if there hasn't been a song added then it has an error. | 
| Menu Choice | choice = 4 | Print Pops Called | Print Pops called | error I ran out of time to work out the solution to sorting the songs | 
| Menu Choice | choice = 5 | Quit App | Quit App | ok |
| Menu Choice | choice = 0 | Error Message | Error Message | and try again |
| Menu Choice | choice = 6 | Error Message | Error Message | and try again |
| Menu Choice | choice = "one" | Error Message | Error Message | and try again |

### Black Box Tests on Add Song
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| normal | Song name, artist name, number of plays | add song and print list| add song and print list | ok
| erroneous| null, null, null| error | error and try again| ok
| erroneous| song name, artist name, two hundred| add song and artist name but error for the number of plays| ok

### Black Box Tests on Remove Song
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| normal | Song name, artist name, number of plays | add song and print list| add song and print list | ok
| erroneous| null, null, null| error | error and try again| ok
| erroneous| song name, artist name, two hundred| add song and artist name but error for the number of plays| ok

### Black Box Tests on Print Songs
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Normal| print| print list| prints list but has error| error
| added song| print | print list with added song| prints list| ok
| removed song| print | print list with removed song | prints list with removed song but has the same error as normal|
| add and remove song| prints list with added and removed song| prints list| ok

## Evaluation
The student should add five limitations or useful extensions that could be added to the application

1. Extension: To improve this code I would add comments and clearer names for the classes, methods and objects.
2. Limitation: A limitation of this program is that it cant add multiple songs.
3. Extension: a useful extension to the program could be to automatically search the web for the number of play of a song.
4. Limitation: The program cant search for songs over or under a given amount of plays
5. Extension: having a more user-friendly interface or output.

