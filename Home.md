# Report: Etch-A-Sketch

### Benjamin Eicher
### Final Project - ECE287

## **Description**
The goal of the project was to create an Etch-A-Sketch drawing software on an Altera DE2-115 Board. A user can switch between three different canvases, accessing the different canvases by using switches on the board. When the write enable switch is turned to high, the user can draw on the canvas using the four buttons on the board.
## **Background Information**
One of the first challenges of the project was figuring out how to display a white screen on the monitor for the user to draw on. My previous partner and classmate Mika Burmester designed the template for a VGA display using the DE2-115 Board, which his repository is here: [Mika's VGA template](https://github.com/Mikaburrie/vga-template)

Once implementing the new VGA modules was finished, the next step was saving the pixels drawn on the screen for the VGA module. The solution that was successful for this project was using the DE2-115’s onboard memory to save each pixel for the VGA module to draw. The VGA Module would draw either a black or white pixel to each pixel on the screen once the reset switch is set to high.
## **Process**
This section aims to provide an understanding of the design and how to use the program. Once the user sets the reset switch to high, the board will display the selected memory slot on the screen (the display from the board will be called from this point a 'canvas'), default to canvas 1. When the user changes the rightmost memory switch to high, the board will display canvas 2. When the user changes the rightmost memory switch to low and the leftmost memory switch to high, the board will display canvas 3. Once the desired canvas is selected, the user may begin to draw by using the four buttons provided on the board, which are set (in left to right order) to left, down, up, and right. If the user desires to change canvases, they may do so at any time by changing the memory switches. When changing to a different canvas, the current pixel the user is drawing at in the previous canvas will be the current pixel the user is drawing at in the canvas that is switched to. The pin assignments for the project are displayed in the image below.

![The Pin Assignments for the project](https://github.com/eicherbe/Eicherbe-EtchASketch-ECE287/blob/main/de2-115%20setup.jpg)

A demonstration of the project as described above is viewable in [this video](https://youtube.com/shorts/yrEkh4jXnQA?feature=share)

## **Results**

The project is in a working state that allows for users to draw images using the buttons on the FPGA, as well as allow for users to switch to three different canvases for drawing. The user can move diagonal while drawing to allow for more complex images.

One of the main issues I ran into while working with the user's cursor for drawing was the movement speed of the cursor was too fast to allow for accurate drawings. My solution to the cursor speed was to take the clock's 50,000,000 cycles a second and divide it by 10,000,000 cycles, to allow for the cursor to move 5 pixels a second. This rate of pixels is an adequate speed for drawing, as compared to the previous 50,000,000 pixels a second. A snippet of the cursor's code, and the slower clock implementation is shown in the image below.

To showcase the project, I drew a simple image of a four legged creature.
![A showcase of the project and my artistic ability](https://github.com/eicherbe/Eicherbe-EtchASketch-ECE287/blob/main/Drawing.jpg)
 
## **Conclusion**
In conclusion, the project was successful. The Altera DE2-115 Board was able to store each bit on the screen into memory to save the user’s drawing. The DE2-115 was also able to save three separate canvases to memory, allowing the user to switch between the canvases as desired. The write enable switch allows for users to create images that are not connected with solid lines, allowing for more artistic freedom within the program.

