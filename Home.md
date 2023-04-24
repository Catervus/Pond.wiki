# **Documentation**

## **How to get started**
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.


## **Rendering**

### **Shapes**

#### Pixel
`int Pond_DrawPixel(int _x, int _y, Pond_Colour _col)`
-  **Renders a pixel at x and y with colour to the screen.**
- _x: x position of the pixel to render
- _y: y position of the pixel to render
- _col: colour of the pixel
- returns: 1 if successful

***

#### Line
`int Pond_DrawLine(int _x1, int _y1, int _x2, int _y2, Pond_Colour _col)`
- **Renders a pixel at x and y with colour to the screen.**
- _x1: x position of 1. coordinate of line
- _y1: y position of 1. coordinate of line
- _x2: x position of 2. coordinate of line
- _y2: y position of 2. coordinate of line
- _col: colour of the line
- returns: 1 if successful

***

#### Polygon
`int Pond_DrawPolygon(Pond_Vector2Int _points[], int _arraysize, Pond_Colour _col)`
- **Renders a polygon by drawing lines between passed points.**
- _points: the points to be connected by lines
- _arraysize: amount of points
- _col: colour of the polygon line
- returns: 1 if successful

***

#### Rectangle
`int Pond_DrawRect(int _x1, int _y1, int _x2, int _y2, Pond_Colour _col, bool _fill)`
- **Renders a rectangle by giving top-left and bottom-right coordinates with colour to the screen.**
- _x1: x position of 1. coordinate of line
- _y1: y position of 1. coordinate of line
- _x2: x-pos of 2. coordinate of line
- _y2: y-pos of 2. coordinate of line
- _col: the colour of the line
- returns: 1 if successful

***

#### Rectangle by dimensions
`int Pond_DrawRectByDimensions(int _x, int _y, int _w, int _h, Pond_Colour _col, bool _fill)`
- **Renders a rectangle by giving a coordinate, width and height values.**
- _x: x position of the rectangle, corresponds to the top-left position of the rectangle
- _y: y position of the rectangle, corresponds to the top-left position of the rectangle
- _w: width of the rectangle
- _y: height of the rectangle
- _col: colour of the line
- _fill: true or 1 if the rectangle should be filled, false or 0 if not
- returns: 1 if successful

***

#### Circle
`int Pond_DrawCircle(int _x, int _y, int _radius, Pond_Colour _col, bool _fill)`
- **Renders a circle around passed coordinate with passed radius and colour.**
- _x: the x position of the circle center
- _y: the y position of the circle center
- _radius: radius of the circle
- _col: the colour of the circle
- _fill: true or 1 if the circle should be filled, false or 0 if not
- returns: 1 if successful

### **Images & Sprites**

#### Load Texture
`Pond_Texture* Pond_LoadTexture(char* _filepath, POND_TEXTURE_BLEND_MODE _blendmode)`
- **Loads a texture-file and returns a Pond_Texture pointer. Returned pointer is allocated in memory (can be freed with Pond_FreeTexture). Blendmode determines if texture should have a blur (Pixel Art should have no blending).**
- _filepath: filepath of the texture
- _blendmode: blendmode of the texture
- returns: the pointer to allocated Pond_Texture

***
