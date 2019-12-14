Welcome to the Pong-Cyclone2 wiki!

What is Pong?

Pong is a classic video game in which two players compete to get a “ball” past the other player. By sliding their respective bars up and down the screen they can reflect the ball back towards the other side. In our rendension you have one life. First to miss the ball loses.

Improvements
	
In its current stage the program does no lock the player bars on the screen. When going too far into the border, a players bar can wrap the other side unexpectedly causing them to miss the ball. This can be fixed by using the same collision system used to reflect the ball when it hits a border.

Design
	
Almost the entirety of the project was manipulating the VGA output on the cyclone 2. Starting from a VGA driver source code created by Will Green (link in citation section). His simple code created four squares overlapping each other on the screen. From this simple design my partner and I were able to decipher how to create different sized objects and how to place them in different areas of the screen. See figure 1 to view the grid placement of the VGA. After developing the two player’s bars and the ball it was on to the task of getting things to move. We started with player bars as they only needed to move vertically. We fixed the bars X positions and overall height, and then using finite state machines were able to change the Y position using the detection of a key press in conjunction with a developed counter based on the board clock. We made the counter because if we set the movement speed based on the board clock the bars moved up and down far to fast. The counter when set to a high number like 1250000 allowed us to slow down the speed of the movement. The ball movement was a much more difficult task. In order to achieve this we made four movement states, a stay still state, and a game over state. In each of the four movement states the ball follows a specified vector, moving up and left, down and right, and so on. When a collision with barriers is detected it changes to the next corresponding movement state. If it collides with either of the players barriers, not their bars, it sends a game over signal and the game changes to the game over screen. Lastly we created a title screen and game over screen to make the game better aesthetically. We hardcoded the lettering into their own VGA coordinates and printed them to the screen when in the correct state.

![](https://timetoexplore.net/s/vga640x480.jpg)
Figure 1 - grid design of VGA pixels


Menu Design
	
The design of the menu was a long and tedious option. To create the most of the lettering, we used a Google Doc so one of us could write out all the lines of code, which were just bars to create letters. The other would just move the code into Quartus and  would occasionally update the program when enough lines were added. ON the title screen, “Sudden Death Pong”, the main font was based off a blocky style we found on fontmeme.com, and transcribed into an 8x8 style. No outside assistance, tools or other programs were used to create the screens, just a lot of time and effort. The other font used for “Pong” was a series of large blocks coded into the VGA with no sense of style. Trial and error was mainly used to determine if the position was aesthetically pleasing and if the letters were readable. The choice to use a red background was to show that the title was serious; this is death pong.
	The Game Over screen consisted of the same stylized font, made by following the same ideas as above. Less involved than the title screen, we were able to copy over some letters already made and update the values for their position. The screen is a combination of light grey text on a black background reading “Game Over”.


Video of Project
	
https://www.youtube.com/watch?v=jmDsZHNPMfM&feature=youtu.be

Conclusion
	
This was a very fun project to do. If anyone is interested in developing their own video games on FPGA devices, we highly recommend creating pong. The idea is simple but the development can become difficult. Possible improvements that could make the game more interesting can range from changing the ball speed as the game runs longer, randomizing the reflection vector of when the ball hits a barrier, and some simple tweaks to the border design and bars to make the game look a little better. Overall, found the VGA to be a challenging but rewarding piece of equipment.


Citation

Will Green - https://timetoexplore.net/blog/arty-fpga-vga-verilog-01
