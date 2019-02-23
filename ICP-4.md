Sources Code
https://github.com/Sang-Ly/ICP-4/blob/master/ICP%204

video
https://www.youtube.com/watch?v=WhbVd9RA7yc&feature=youtu.be

### Introduction
Creating an in class project that allow user to tweet the weather of their location or any location and post it on Twitter using Node Red. 

### Objectives
The objective of this in class project is to have multiple ways to post a tweet on Twitter. One method that can be use is via Twitter itself. Another method is to use Node Red which is a flow base program that allow user to send their local or any area weather to Twitter post account.

### Approach/Method
The approach that I followed to complete this task was to download Node Red and follow the guide on how to create simple Node Red program before I actually started the main in class project. Once I was able to understand the tools within Node Red I begin to create an account at weather map to find the API key so I could use for location tracking. Once I've gotten the API key, I went into the Node Red openweathermap editor to enter my information. Such as, the API key, and location whether if it is coordinate or the actual name. After entering the following information into open weather map, the next thing I did was create an input and output. Along with a function so that I can translate the string coming from my input to a description so user can be able to read. And lastly input the tweet editor.

### Workflow
I made sure that the open weather map were working properly before moving on and creating more input. I only connected the input open weather map and output to do demo tests. This allow me to view the output and if I need to make changes I was able to, and it would be less confusing due to only having 3 editor comparing to having more. After the open weather map work as intended, I moved on and added a function. With the function I was able to translate the input into a description so that the user can be able to read. Afterward I added the tweet and enter my information for my Twitter account. So that, the information from the weather map can be posted on my Twitter account.
<a href="http://tinypic.com?ref=34e7ub5" target="_blank"><img src="http://i65.tinypic.com/34e7ub5.png" border="0" alt="Image and video hosting by TinyPic"></a>

### Circuit Diagram
<a href="http://tinypic.com?ref=hvw1zr" target="_blank"><img src="http://i66.tinypic.com/hvw1zr.png" border="0" alt="Image and video hosting by TinyPic"></a>
This circuit Diagram shows the input as the name inject. The open weather map which allow me to display weather from any location. The function extractTweetMessage allow me to translate the inject information from the weather to a more readable description for the reader. The message payload was an output that help me debug whenever there were bugs. And lastly the Tweet social allow me to post the weather onto my Twitter Account.

### Parameter
In this in class project I had to install Node Red along with other installation application. Such as, the open weather map because Node Red did not come pre-installation of weather map.

### Evaluation/Discussion
I decided since this is my first time working with Node Red. The best example for me was to follow the guideline that was place in the power point. The slides helped me to understand how to use this application. After understanding the application, I started out slow by incorporating each component one by one. First I started with the input, open weather map and output to test the result I will get from those three editor. After finding success, I moved on and added the function editor. Which allow me to translate the difficult reading weather output to a more user friendly readable output.
And lastly I added the Twitter account so that I can tweet the weather to Twitter via Node Red.

### Conclusion
Conclusion for ICP 4 I was able to complete the model and I was able to post the weather of Kansas City onto my Twitter account. I was able to learn about Node Red and how to use the open weather map on top learning how to create an API key from Twitter.

