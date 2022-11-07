Welcome to the Josh-Repository wiki!

Assignment Task
Mytask is to develop a basic console application that will emulate the main features of a music streaming service
such as Spotify or Apple Music. I need to code a basic application that is able to store a list of song objects. Each
song object should be able to store the artist’s name, the song title and the current number of times the song has
been played.

My application should have the following features:
1. Add a new song to the list of songs
2. Remove a song from the list of songs
3. Print a list of all the songs stored
4. Print a list of songs over a given number of plays 



I created an array list and printed it to test
![image](https://user-images.githubusercontent.com/114746562/197349431-ee570430-c4d1-4659-b1f7-3734f228f20b.png)


Testing the else if statement:

Add song (1)
![image](https://user-images.githubusercontent.com/114746562/197356380-e00bad47-0a9c-4229-b690-34220214518d.png)

Display songs (3)
![image](https://user-images.githubusercontent.com/114746562/197356439-28bf5201-0b6d-423a-8047-d93916c31280.png)

I need to make the code remember that I've added a song


I attempted to remove a song but the code only let me input a string and did not respond different ly if the string was correct and kept looping the same part of the if statement:
![image](https://user-images.githubusercontent.com/114746562/199023696-f67155dd-54ef-44db-a33e-1603736b7d0a.png)

I have setup a while loop that gives the user the ability to end the program:
![image](https://user-images.githubusercontent.com/114746562/199025451-fd83b867-cb86-4c1f-afb1-fea036fbba40.png)

remove song does not work
![image](https://user-images.githubusercontent.com/114746562/199245900-65c7e07c-2ec8-4db9-b654-37f91ae6fe51.png)

Whoops
![image](https://user-images.githubusercontent.com/114746562/199248700-ea370b43-1ddb-4f0e-8cc0-114f4151934d.png)

Getting a strange error when I attempt to print the code
![image](https://user-images.githubusercontent.com/114746562/199262907-356e1c30-182a-4271-b6d7-8382091a6d84.png)

I managed to add user input into the array list
![image](https://user-images.githubusercontent.com/114746562/200126491-c031b0e8-6bfc-4064-9d29-fc8226da4d72.png)

I am having trouble removing entries from the array list
![image](https://user-images.githubusercontent.com/114746562/200131008-8ef74104-8a8a-40b2-9eb3-1f18e8099637.png)

I got this error when I attempted to remove a song
![image](https://user-images.githubusercontent.com/114746562/200177003-83ea834a-ccd9-4707-97c6-4d170e8bf8e5.png)

I experimented with the error to check if I had to enter the exact thing the terminal says but that was not the case
![image](https://user-images.githubusercontent.com/114746562/200177220-d826321e-0b8e-491f-9b0b-4fded7a640d8.png)

I got remove song working:
![image](https://user-images.githubusercontent.com/114746562/200181772-e503d8e5-6ab5-43c7-b424-70319def1b22.png)

---------------------------------------Here I am showing each command working----------------------------------------------
Start:
![image](https://user-images.githubusercontent.com/114746562/200195625-0e1915bd-6952-41c9-ae4f-e72f75f787a7.png)

1: Add song and show all songs
![image](https://user-images.githubusercontent.com/114746562/200195729-d601de31-2ea5-4917-8ffe-b9fb7232015c.png)

2:Remove Songs and show all songs
![image](https://user-images.githubusercontent.com/114746562/200195762-7b245cc0-75f6-4f1c-a944-05471348eaea.png)

3: Show songs over a value entered by the user
![image](https://user-images.githubusercontent.com/114746562/200195836-48df46e7-4f73-467d-b153-9e2158007ead.png)

4: End program
![image](https://user-images.githubusercontent.com/114746562/200195873-a56d3d3c-110f-4086-ba2a-3482123a77fa.png)


Errors--
An error I found that I couldn't fix was that if the user chooses a song to remove that is not in the array list an error message is received
![image](https://user-images.githubusercontent.com/114746562/200308763-f245a816-8af1-43e0-9e23-e9a931032b3d.png)

In the future I would make the code respond with a custom error message for the user. This would be something like: "Input not recognised, please enter a valid value"





