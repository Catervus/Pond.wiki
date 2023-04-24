# **Documentation**

## **How to get started**
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.


## **Rendering**

### **Shapes**

#### Pixel
`int Pond_DrawPixel(int _x, int _y, Pond_Colour _col)`
-  **Renders a pixel at x and y with colour to the screen.**
- _x: the x-pos of the pixel to render
- _y: the y-pos of the pixel to render
- _col: the colour of the pixel
- returns: 1 if successful

***

#### Line
`int Pond_DrawLine(int _x1, int _y1, int _x2, int _y2, Pond_Colour _col)`
- **Renders a pixel at x and y with colour to the screen.**
- _x1: the x-pos of 1. coordinate of line
- _y1: the y-pos of 1. coordinate of line
- _x2: the x-pos of 2. coordinate of line
- _y2: the y-pos of 2. coordinate of line
- _col: the colour of the line
- returns: 1 if successful

***

#### Polygon
`int Pond_DrawPolygon(Pond_Vector2Int _points[], int _arraysize, Pond_Colour _col)`
- **Renders a polygon by drawing lines between passes points.**
- _points: the points to be connected by lines
- _arraysize: the amounts of points
- _col: the colour of the polygon line
- returns: 1 if successful

***

int Pond_DrawRect(int _x1, int _y1, int _x2, int _y2, Pond_Colour _col, bool _fill)

##### Renders a rectangle by giving top-left and bottom-right coordinates with colour to the screen.

- _x1: the x-pos of 1. coordinate of line
- _y1: the y-pos of 1. coordinate of line
- _x2: the x-pos of 2. coordinate of line
- _y2: the y-pos of 2. coordinate of line
- _col: the colour of the line
- returns: 1 if successful


### **Images & Sprites**
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum.

Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum.
