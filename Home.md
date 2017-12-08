Welcome to the 287 final-project- wiki!

Group Member: Xin He, Jun Qian, Weiguang Zhao

1.Introduction
 
This project is an Archery video game. This game is a single player game. There has an arrow in the middle of the bottom of the screen, each round, the player will have 3 arrows. On screen, there is a circle target on the middle left side of the screen. When the game start, the target is moving from left to the right on the middle line of the screen, and player need to decide what time to shoot arrow. Also, there is only one shooting direction, which is pointing on the center of the screen.  
  	
There is a scoring rule in this game, each time the arrow hit the target, the player gets a point, if the player hit the target three times then the player wins. And there has two scores on the screen, left is remaining arrow numbers and right is the score that the player gets. Also, the moving speed of the target can be changed, there have three levels that the player can choose. Through press button to change target’s speed across the screen from slow to fast, every time press button the speeds will increase a little bit. The game ends when all three arrows are launched, and between the two scores will show the “game over” words. 
 
Here is the images that shows how our project work on the FPGA based on our VHDL code:

(https://photos.app.goo.gl/6HQUcZN0UaTz2Cip1) 

First is the pin we used on the FPGA board

Key0--reset 

Key1--shoot arrows

Key2--change speeds

Second is the visual effects that are presented--how to play this game

Third is the top-level block diagram we designed

Fourth is the pin assignments we created






2.Design

--Explain your design, include a top-level block diagram

--Separate hardware blocks into different sections (or pages)
  
In the VHDL code, there are five main part in the code, the first part is the main code, it calling other four subprocedures. The other four coding files under the main part are VGA_SYNC; div_clk2; key_debuce and dis_vga. The div_clk2 file is the code for reducing the frequency, from 50MHz down to 25 MHz, which we used for other subprocedures. The file called key_debuce is the one design for reduce the key to shake off. Next one, Vga_sync file is design for the screen resolution, the size we used here is 640*480. The file called dis_vga is actually design all images and scores to the screen.

In the main file, we have 4 inputs and 8 outputs and use 4 components to implement this game to the screen. And, we separate hardware blocks into 4 sections, respectively are clock divider, key debounce, VGA sync and VGA display. 


3.Contributions

--Names: Have a separate section (or page) for each group member and clearly explain your contribution to the project
 
Weiguang Zhao works on three parts, which are the file called VGA_sync; key_debuce and div_clk2. In VGA_sync he writes code about screen resolution, the size we used here is 640*480. The file called key_debuce is design for reduce key to shake off, and make sure that only one signal is transmitted every time the button is pressed. The div_clk2 file is the code for reducing the frequency, from 50MHz down to 25 MHz, which used for other subprocedures. Also, Weiguang combined all sections into main file and connect these parts together make this video game run.
 
Xin He works on output image to screen through VGA. First, she defines the variables that need to be used, and then designs a moving circle target on the left middle line of the screen. Besides, she designs three arrows that come out from the middle of the bottom of the screen, one of each arrow include arrowhead and arrow shaft. And, through delay time that control the launch of arrows to the center of the screen. Also, give accurate position through pixels coordinates to display circle target and arrows on the screen. Besides, Xin did the part about pin assignments in the project. 
 
Jun Qian works on the grading and speed part. He makes the target can move at 3 different speeds, every time press button the speeds will increase, after press three times it will return to the initial speeds. Jun also complete the grading program, when the player presses the shoot button, if arrow hit the target then player score a point vice versa. Also, the screen can show the number of remaining arrows, every time when player shoots an arrow, the number of arrows will reduce by one until it reaches to 0. And both counting numbers always shows on the middle of the screen. When the game end that all three arrows are launched, between both counting numbers will show the “game over” words. 
 

4.Known Issues (if any)

--Issues: Highlight any known issues you may have or bugs that you were unable to resolve

--Possible Solutions: For each of the issues, try to identify a possible solution
 
We mentioned the problem about between grading and shooting arrows. During the demonstration the arrows was visually launched when we pressed the button, that is moving from the bottom and stop when the arrow head hit the center point, and it will take about 1.2 seconds in this process, so there has 1.2 seconds delay. But in the game, the code says is does not care about the delay, as the player press the button, if the target is in the shooting range, then the player gets point immediately. The problem showed up if the player shoots the arrow at the most left side of the target then player will get point, but visually, when the arrow run to the endpoint, the target already moved away. So, we haven’t solved this problem for the time being. The delay of the arrow is actually make sense, we tried let the arrow move as quick as possible, but no matter how fast it move, this bug still exist.
 
One of the solution is do not have the process of arrow moving, when the player press the button, the arrow immediately launched to the target, but this does not make sense. 
Another solution, make another invisible target after this visible circle target. After the visible target showed up 1.2 seconds, then the invisible target follows, and this invisible target would be the grading one. 
 

5.Intellectual Property

--IP: What is your IP in all of your code? Highlight the code that you have written from scratch

The code on the file dis_vga is our IP, most of the code are written by ourselves, especially in the part of create images of circle target and arrows, also included scores and speed part.

--Merits: Identify code/help you received from another student in the class. Mention the student's first and last name.

Student who helped me in the class: Haidet Andrew
(He specifically helps us figure out how to code the VGA displacement and included using pin assignments)
 

6.Conclusion

Overall, we built this project based on a lot of self-studies, including many separable knowledges for coding VHDL. As a beginner, we search a lot of information about VHDL on the Internet, also we get some help from other people, like study on YouTube, GitHub and some VHDL guides help us understand what is VGA and how to achieve the effect we want. The excellent group is the main reason that we can finish this project. We distribute the work to everyone in average, but we still help each other debugging code, learning and understanding new knowledge. 

 
7.References

--Include any and all references to code you have used from online, and any links that you may have referenced through the project

How to implement clock divider in VHDL, surf, May 4, 2016. used in clock divider:

http://surf-vhdl.com/how-to-implement-clock-divider-vhdl/   

Github Web, vga_test, makestuff,  May 9, 2013 From line 50-64, used in vga_sync; 

https://github.com/makestuff/vga_test/blob/master/vhdl/vga_sync/vga_sync.vhdl    

Youtube video “VGA driver from FPGA in VHDL”, daxer, published on Dec 28,2016

https://www.youtube.com/watch?v=eJMYVLPX0no   

How to draw a line on VHDL

https://alteraforum.com/forum/showthread.php?t=32659  

Circuit design and simulation with VHDL; page 317

https://books.google.com/books?id=McTxCwAAQBAJ&pg=PA318&lpg=PA318&dq=VHDL+fpga+draw+line+code&source=bl&ots=6cHVh6FnDK&sig=wggKzOZ0rb4Lwdm_6dgCnqDi4t8&hl=en&sa=X&ved=0ahUKEwj98KLKyvnXAhXm24MKHUCnBGU4ChDoAQhBMAU#v=onepage&q=VHDL%20fpga%20draw%20line%20code&f=false  


