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
 
## **Conclusion**
In conclusion, the project was successful. The Altera DE2-115 Board was able to store each bit on the screen into memory to save the user’s drawing. The DE2-115 was also able to save three separate canvases to memory, allowing the user to switch between the canvases as desired. The write enable switch allows for users to create images that are not connected with solid lines, allowing for more artistic freedom within the program.

