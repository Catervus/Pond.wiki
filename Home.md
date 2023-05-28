# **Documentation**

## **How to get started**
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.


## **Rendering**

#### Set Clear Colour
    int Pond_SetRenderClearColour(Pond_Colour _col)
**Sets the render clear colour. The Renderer clears the screen at the start of each frame with the clear colour.**
- _col: colour to set as render clear colour
- returns: 1 if successful

***

#### Get Colour
    Pond_Colour Pond_GetColour(int _r, int _g, int _b, int _a)
**Returns a Pond_Colour with given RGBA-values.**
- _r: red value
- _g": green value
- _b": blue value
- _a": alpha value
- returns: the Pond_Colour

***

### Structs

#### Pond_Texture
    typedef struct Pond_Texture
    {
	    SDL_Texture* p_textureData;

    } Pond_Texture;

#### Pond_Sprite
    POND_API typedef struct Pond_Sprite
    {
	    Pond_Texture* p_texture;
	    Pond_Rect spriteRect;
	    Pond_Colour colour;
	    double rotationAngle;
	    Pond_Vector2Int rotationAnchor;
	    bool flipX;
	    bool flipY;

    } Pond_Sprite;

#### Pond_Rect
    POND_API typedef struct Pond_Rect
    {
	    int x;
	    int y;
	    int w;
	    int h;

    } Pond_Rect;

***

### **Shapes**

#### Pixel
    int Pond_DrawPixel(int _x, int _y, Pond_Colour _col)
**Renders a pixel at x and y with colour to the screen.**
- _x: x position of the pixel to render
- _y: y position of the pixel to render
- _col: colour of the pixel
- returns: 1 if successful

***

#### Line
    int Pond_DrawLine(int _x1, int _y1, int _x2, int _y2, Pond_Colour _col)
**Renders a pixel at x and y with colour to the screen.**
- _x1: x position of 1. coordinate of line
- _y1: y position of 1. coordinate of line
- _x2: x position of 2. coordinate of line
- _y2: y position of 2. coordinate of line
- _col: colour of the line
- returns: 1 if successful

***

#### Polygon
    int Pond_DrawPolygon(Pond_Vector2Int _points[], int _arraysize, Pond_Colour _col)
**Renders a polygon by drawing lines between passed points.**
- _points: the points to be connected by lines
- _arraysize: amount of points
- _col: colour of the polygon line
- returns: 1 if successful

***

#### Rectangle
    int Pond_DrawRect(int _x1, int _y1, int _x2, int _y2, Pond_Colour _col, bool _fill)
**Renders a rectangle by giving top-left and bottom-right coordinates with colour to the screen.**
- _x1: x position of 1. coordinate of line
- _y1: y position of 1. coordinate of line
- _x2: x-pos of 2. coordinate of line
- _y2: y-pos of 2. coordinate of line
- _col: the colour of the line
- returns: 1 if successful

***

#### Rectangle by dimensions
    int Pond_DrawRectByDimensions(int _x, int _y, int _w, int _h, Pond_Colour _col, bool _fill)
**Renders a rectangle by giving a coordinate, width and height values.**
- _x: x position of the rectangle, corresponds to the top-left position of the rectangle
- _y: y position of the rectangle, corresponds to the top-left position of the rectangle
- _w: width of the rectangle
- _y: height of the rectangle
- _col: colour of the line
- _fill: true or 1 if the rectangle should be filled, false or 0 if not
- returns: 1 if successful

***

#### Circle
    int Pond_DrawCircle(int _x, int _y, int _radius, Pond_Colour _col, bool _fill)
**Renders a circle around passed coordinate with passed radius and colour.**
- _x: the x position of the circle center
- _y: the y position of the circle center
- _radius: radius of the circle
- _col: the colour of the circle
- _fill: true or 1 if the circle should be filled, false or 0 if not
- returns: 1 if successful

***

### **Images & Sprites**

#### Load Texture
    Pond_Texture* Pond_LoadTexture(char* _filepath, POND_TEXTURE_BLEND_MODE _blendmode)
**Loads a texture-file and returns a Pond_Texture pointer. Returned pointer is allocated in memory (can be freed with Pond_FreeTexture). Blendmode determines if texture should have a blur (Pixel Art should have no blending).**
- _filepath: filepath of the texture
- _blendmode: blendmode of the texture
- returns: the pointer to allocated Pond_Texture

***

#### Free Texture
    int Pond_FreeTexture(Pond_Texture* _p_texture)
**Frees passed texture from memory.**
- _p_texture: the Pond_Texture to free
- returns: 1 if successful

***

#### Draw Texture
    int Pond_DrawTexture(Pond_Texture* _tex, int _x, int _y, float _xscale, float _yscale, int _alpha)
**Draws a texture at passed coordinates with passed scale. The texture will be drawn with its top-left corner at passed coordinates.**
- _tex: the Pond_Texture to draw
- _x: x-pos of the left side of the texture
- _y: y-pos of the top side of the texture
- _xscale: x-scale to draw the texture with
- _yscale: the y scale to draw the texture with
- _alpha: alpha value to draw the texture with (ranges 0-255)
- returns: 1 if successful

***

#### Draw Texture
    int Pond_DrawTexturePortion(Pond_Texture* _tex, Pond_Rect _portion, int _x, int _y, float _xscale, float _yscale, int _alpha)
**Draws a portion of a texture at passed coordinates with passed scale. The texture will be drawn with its top-left corner at passed coordinates.**
- _tex: the Pond_Texture to draw
- _portion: the portion of the texture as a Pond_Rect
- _x: x-pos of the left side of the texture
- _y: y-pos of the top side of the texture
- _xscale: x-scale to draw the texture with
- _yscale: the y scale to draw the texture with
- _alpha: alpha value to draw the texture with (ranges 0-255)
- returns: 1 if successful

***

#### Draw Texture Advanced
    int Pond_DrawTextureAdvanced(Pond_Texture* _tex, Pond_Rect _portion, int _x, int _y, float _xscale, float _yscale, Pond_Colour _colourtint, int 
                                  _rotationangle, Pond_Vector2Int _rotation)
**Draws a portion of a texture at passed coordinates with passed scale, colour tint and rotation around anchor. The texture will be drawn with its top-left corner at passed coordinates. The rotation rotates clockwise around the anchor, which is a position dependent on the top-left of the texture.**
- _tex: the Pond_Texture to draw
- _portion: the portion of the texture as a Pond_Rect
- _x: x-pos of the left side of the texture
- _y: y-pos of the top side of the texture
- _xscale: x-scale to draw the texture with
- _yscale: y-scale to draw the texture with
- _colourtint: colour tint of the texture (ranges 0-255)
- _rotationangle: rotation angle to draw
- _rotationanchor: anchor to rotate around as Pond_Vector2Int
- returns: 1 if successful

***

#### Get Texture Size
    Pond_Vector2Int Pond_GetTextureSize(Pond_Texture* _p_texture)
**Returns the size of passed Pond_Texture as Pond_Vector2Int.**
- _p_texture: Pond_Texture to get size of
- returns: size of Pond_Texture as Pond_Vector2Int

***

#### Set Texture Scale Quality
    int Pond_SetTextureScaleQuality(int _rendermode)

***

#### Init Sprite
     Pond_Sprite* Pond_InitSprite(Pond_Texture* _p_texture)
**Allocates a Pond_Sprite in memory and returns the pointer (can be freed with Pond_FreeSprite). Pond_Sprite has the passed texture as texture-data.**
- _p_texture: the texture the Pond_Sprite should have
- returns: allocated Pond_Sprite

***

#### Free Sprite
    int Pond_FreeSprite(Pond_Sprite* _p_sprite)
**Frees passed Pond_Sprite from memory. This function should be used over manual freeing!**
- _p_sprite: the Pond_Sprite to free
- returns: 1 if successful

***

#### Draw Sprite
    int Pond_DrawSprite(Pond_Sprite* _tex, int _x, int _y, float _xscale, float _yscale)
**Draws a sprite at passed coordinates with passed scale. The Sprite will be drawn with its top-left corner at passed coordinates. It is to note that Pond_Sprite saves data such as colour, rotation, sprite portion and if its flipped at it's axes.**
- _sprite: Pond_Sprite to draw
- _x: x-pos of the left side of the sprite
- _y: y-pos of the top side of the sprite
- _xscale: x-scale of the sprite
- _yscale: y-scale of the sprite
- returns: 1 if successful

***

#### Set Sprite Texture
    int Pond_SetSpriteTexture(Pond_Sprite* _p_sprite, Pond_Texture* _p_texture)
**Sets the texture-data of the passed Pond_Sprite to passed Pond_Texture**
- _p_sprite: Pond_Sprite to change the texture-data of
- _p_texture: the new texture-data of the Pond_Sprite
- returns: 1 if successful

***

#### Set Sprite Rectangle
    int Pond_SetSpriteRect(Pond_Sprite* _p_sprite, int _x, int _y, int _w, int _h)
**Sets the portion to draw of passed Pond_Sprite.**
- _p_sprite: the Pond_Sprite to change
- _x: x-coordinate of portion in texture
- _y: y-coordinate of portion in texture
- _w: width of portion in texture
- _h: height of portion in texture
- returns: 1 if successful

***

#### Set Sprite Colour
    int Pond_SetSpriteColour(Pond_Sprite* _p_sprite, int _r, int _g, int _b, int _a)
**Sets the colour of passed Pond_Sprite.**
- _p_sprite: the Pond_Sprite to change
- _r: red value
- _g: green value
- _b: blue value
- _a: alpha value
- returns: 1 if successful

***

#### Set Sprite Rotation
    int Pond_SetSpriteRotation(Pond_Sprite* _p_sprite, double _rotationangle)
**Sets the rotation angle of passed Pond_Sprite.**
- _p_sprite: the Pond_Sprite to change
- _rotationangle: new rotation angle
- returns: 1 if successful

***

#### Set Sprite Rotation Anchor
    int Pond_SetSpriteRotationAnchor(Pond_Sprite* _p_sprite, int _x, int _y)
**Sets the rotation anchor of passed Pond_Sprite. Rotation of Pond_Sprite rotates around anchor.**
- _p_sprite: the Pond_Sprite to change
- _x: x-coordinate of the rotation anchor in texture of Pond_Sprite
- _y: y-coordinate of the rotation anchor in texture of Pond_Sprite
- returns: 1 if successful

***

#### Get Texture Size
    Pond_Vector2Int Pond_GetTextureSize(Pond_Texture* _p_texture)
**Returns the dimensions of passed Pond_Texture as Pond_Vector2Int**
- _p_texture: the Pond_Texture
- returns: size of Pond_Texture as Pond_Vector2Int

***

## **Input**

### Structs

***

### Enums
`**All Keyboard Keys**
        typedef enum Pond_KeyboardKey
        {
	    POND_KEYBOARD_KEY_UNKNOWN_0 = 0,
	    POND_KEYBOARD_KEY_UNKNOWN_1 = 1,
	    POND_KEYBOARD_KEY_UNKNOWN_2 = 2,
	    POND_KEYBOARD_KEY_UNKNOWN_3 = 3,
		 
	POND_KEYBOARD_KEY_A = 4,
	POND_KEYBOARD_KEY_B = 5,
	POND_KEYBOARD_KEY_C = 6,
	POND_KEYBOARD_KEY_D = 7,
	POND_KEYBOARD_KEY_E = 8,
	POND_KEYBOARD_KEY_F = 9,
	POND_KEYBOARD_KEY_G = 10,
	POND_KEYBOARD_KEY_H = 11,
	POND_KEYBOARD_KEY_I = 12,
	POND_KEYBOARD_KEY_J = 13,
	POND_KEYBOARD_KEY_K = 14,
	POND_KEYBOARD_KEY_L = 15,
	POND_KEYBOARD_KEY_M = 16,
	POND_KEYBOARD_KEY_N = 17,
	POND_KEYBOARD_KEY_O = 18,
	POND_KEYBOARD_KEY_P = 19,
	POND_KEYBOARD_KEY_Q = 20,
	POND_KEYBOARD_KEY_R = 21,
	POND_KEYBOARD_KEY_S = 22,
	POND_KEYBOARD_KEY_T = 23,
	POND_KEYBOARD_KEY_U = 24,
	POND_KEYBOARD_KEY_V = 25,
	POND_KEYBOARD_KEY_W = 26,
	POND_KEYBOARD_KEY_X = 27,
	POND_KEYBOARD_KEY_Y = 28,
	POND_KEYBOARD_KEY_Z = 29,
		 
	POND_KEYBOARD_KEY_1 = 30,
	POND_KEYBOARD_KEY_2 = 31,
	POND_KEYBOARD_KEY_3 = 32,
	POND_KEYBOARD_KEY_4 = 33,
	POND_KEYBOARD_KEY_5 = 34,
	POND_KEYBOARD_KEY_6 = 35,
	POND_KEYBOARD_KEY_7 = 36,
	POND_KEYBOARD_KEY_8 = 37,
	POND_KEYBOARD_KEY_9 = 38,
	POND_KEYBOARD_KEY_0 = 39,
		 
	POND_KEYBOARD_KEY_RETURN = 40,
	POND_KEYBOARD_KEY_ESCAPE = 41,
	POND_KEYBOARD_KEY_BACKSPACE = 42,
	POND_KEYBOARD_KEY_TAB = 43,
	POND_KEYBOARD_KEY_SPACE = 44,
		 
	POND_KEYBOARD_KEY_MINUS = 45,
	POND_KEYBOARD_KEY_EQUALS = 46,
	POND_KEYBOARD_KEY_LEFTBRACKET = 47,
	POND_KEYBOARD_KEY_RIGHTBRACKET = 48,
	POND_KEYBOARD_KEY_BACKSLASH = 49,
	POND_KEYBOARD_KEY_NONUSHASH = 50,
	POND_KEYBOARD_KEY_SEMICOLON = 51,
	POND_KEYBOARD_KEY_APOSTROPHE = 52,
	POND_KEYBOARD_KEY_GRAVE = 53,
	POND_KEYBOARD_KEY_COMMA = 54,
	POND_KEYBOARD_KEY_PERIOD = 55,
	POND_KEYBOARD_KEY_SLASH = 56,
		 
	POND_KEYBOARD_KEY_CAPSLOCK = 57,
		 
	POND_KEYBOARD_KEY_F1 = 58,
	POND_KEYBOARD_KEY_F2 = 59,
	POND_KEYBOARD_KEY_F3 = 60,
	POND_KEYBOARD_KEY_F4 = 61,
	POND_KEYBOARD_KEY_F5 = 62,
	POND_KEYBOARD_KEY_F6 = 63,
	POND_KEYBOARD_KEY_F7 = 64,
	POND_KEYBOARD_KEY_F8 = 65,
	POND_KEYBOARD_KEY_F9 = 66,
	POND_KEYBOARD_KEY_F10 = 67,
	POND_KEYBOARD_KEY_F11 = 68,
	POND_KEYBOARD_KEY_F12 = 69,
		 
	POND_KEYBOARD_KEY_PRINTSCREEN = 70,
	POND_KEYBOARD_KEY_SCROLLLOCK = 71,
	POND_KEYBOARD_KEY_PAUSE = 72,
	POND_KEYBOARD_KEY_INSERT = 73,
	POND_KEYBOARD_KEY_HOME = 74,
	POND_KEYBOARD_KEY_PAGEUP = 75,
	POND_KEYBOARD_KEY_DELETE = 76,
	POND_KEYBOARD_KEY_END = 77,
	POND_KEYBOARD_KEY_PAGEDOWN = 78,
	POND_KEYBOARD_KEY_RIGHT = 79,
	POND_KEYBOARD_KEY_LEFT = 80,
	POND_KEYBOARD_KEY_DOWN = 81,
	POND_KEYBOARD_KEY_UP = 82,
		 
	POND_KEYBOARD_KEY_NUMLOCKCLEAR = 83,
	POND_KEYBOARD_KEY_KP_DIVIDE = 84,
	POND_KEYBOARD_KEY_KP_MULTIPLY = 85,
	POND_KEYBOARD_KEY_KP_MINUS = 86,
	POND_KEYBOARD_KEY_KP_PLUS = 87,
	POND_KEYBOARD_KEY_KP_ENTER = 88,
	POND_KEYBOARD_KEY_KP_1 = 89,
	POND_KEYBOARD_KEY_KP_2 = 90,
	POND_KEYBOARD_KEY_KP_3 = 91,
	POND_KEYBOARD_KEY_KP_4 = 92,
	POND_KEYBOARD_KEY_KP_5 = 93,
	POND_KEYBOARD_KEY_KP_6 = 94,
	POND_KEYBOARD_KEY_KP_7 = 95,
	POND_KEYBOARD_KEY_KP_8 = 96,
	POND_KEYBOARD_KEY_KP_9 = 97,
	POND_KEYBOARD_KEY_KP_0 = 98,
	POND_KEYBOARD_KEY_KP_PERIOD = 99,
		 
	POND_KEYBOARD_KEY_NONUSBACKSLASH = 100,
	POND_KEYBOARD_KEY_APPLICATION = 101,
	POND_KEYBOARD_KEY_POWER = 102,
	POND_KEYBOARD_KEY_KP_EQUALS = 103,
	POND_KEYBOARD_KEY_F13 = 104,
	POND_KEYBOARD_KEY_F14 = 105,
	POND_KEYBOARD_KEY_F15 = 106,
	POND_KEYBOARD_KEY_F16 = 107,
	POND_KEYBOARD_KEY_F17 = 108,
	POND_KEYBOARD_KEY_F18 = 109,
	POND_KEYBOARD_KEY_F19 = 110,
	POND_KEYBOARD_KEY_F20 = 111,
	POND_KEYBOARD_KEY_F21 = 112,
	POND_KEYBOARD_KEY_F22 = 113,
	POND_KEYBOARD_KEY_F23 = 114,
	POND_KEYBOARD_KEY_F24 = 115,
	POND_KEYBOARD_KEY_EXECUTE = 116,
	POND_KEYBOARD_KEY_HELP = 117,
	POND_KEYBOARD_KEY_MENU = 118,
	POND_KEYBOARD_KEY_SELECT = 119,
	POND_KEYBOARD_KEY_STOP = 120,
	POND_KEYBOARD_KEY_AGAIN = 121,
	POND_KEYBOARD_KEY_UNDO = 122,
	POND_KEYBOARD_KEY_CUT = 123,
	POND_KEYBOARD_KEY_COPY = 124,
	POND_KEYBOARD_KEY_PASTE = 125,
	POND_KEYBOARD_KEY_FIND = 126,
	POND_KEYBOARD_KEY_MUTE = 127,
	POND_KEYBOARD_KEY_VOLUMEUP = 128,
	POND_KEYBOARD_KEY_VOLUMEDOWN = 129,
		 
	POND_KEYBOARD_KEY_LOCKINGCAPSLOCK = 130,
	POND_KEYBOARD_KEY_LOCKINGNUMLOCK = 131,
	POND_KEYBOARD_KEY_LOCKINGSCROLLLOCK = 132,
		 
	POND_KEYBOARD_KEY_KP_COMMA = 133,
	POND_KEYBOARD_KEY_KP_EQUALSAS400 = 134,
		 
	POND_KEYBOARD_KEY_INTERNATIONAL1 = 135,
		 
	POND_KEYBOARD_KEY_INTERNATIONAL2 = 136,
	POND_KEYBOARD_KEY_INTERNATIONAL3 = 137,
	POND_KEYBOARD_KEY_INTERNATIONAL4 = 138,
	POND_KEYBOARD_KEY_INTERNATIONAL5 = 139,
	POND_KEYBOARD_KEY_INTERNATIONAL6 = 140,
	POND_KEYBOARD_KEY_INTERNATIONAL7 = 141,
	POND_KEYBOARD_KEY_INTERNATIONAL8 = 142,
	POND_KEYBOARD_KEY_INTERNATIONAL9 = 143,
	POND_KEYBOARD_KEY_LANG1 = 144,
	POND_KEYBOARD_KEY_LANG2 = 145,
	POND_KEYBOARD_KEY_LANG3 = 146,
	POND_KEYBOARD_KEY_LANG4 = 147,
	POND_KEYBOARD_KEY_LANG5 = 148,
	POND_KEYBOARD_KEY_LANG6 = 149,
	POND_KEYBOARD_KEY_LANG7 = 150,
	POND_KEYBOARD_KEY_LANG8 = 151,
	POND_KEYBOARD_KEY_LANG9 = 152,
		 
	POND_KEYBOARD_KEY_ALTERASE = 153,
	POND_KEYBOARD_KEY_SYSREQ = 154,
	POND_KEYBOARD_KEY_CANCEL = 155,
	POND_KEYBOARD_KEY_CLEAR = 156,
	POND_KEYBOARD_KEY_PRIOR = 157,
	POND_KEYBOARD_KEY_RETURN2 = 158,
	POND_KEYBOARD_KEY_SEPARATOR = 159,
	POND_KEYBOARD_KEY_OUT = 160,
	POND_KEYBOARD_KEY_OPER = 161,
	POND_KEYBOARD_KEY_CLEARAGAIN = 162,
	POND_KEYBOARD_KEY_CRSEL = 163,
	POND_KEYBOARD_KEY_EXSEL = 164,
		 
	POND_KEYBOARD_KEY_KP_00 = 176,
	POND_KEYBOARD_KEY_KP_000 = 177,
	POND_KEYBOARD_KEY_THOUSANDSSEPARATOR = 178,
	POND_KEYBOARD_KEY_DECIMALSEPARATOR = 179,
	POND_KEYBOARD_KEY_CURRENCYUNIT = 180,
	POND_KEYBOARD_KEY_CURRENCYSUBUNIT = 181,
	POND_KEYBOARD_KEY_KP_LEFTPAREN = 182,
	POND_KEYBOARD_KEY_KP_RIGHTPAREN = 183,
	POND_KEYBOARD_KEY_KP_LEFTBRACE = 184,
	POND_KEYBOARD_KEY_KP_RIGHTBRACE = 185,
	POND_KEYBOARD_KEY_KP_TAB = 186,
	POND_KEYBOARD_KEY_KP_BACKSPACE = 187,
	POND_KEYBOARD_KEY_KP_A = 188,
	POND_KEYBOARD_KEY_KP_B = 189,
	POND_KEYBOARD_KEY_KP_C = 190,
	POND_KEYBOARD_KEY_KP_D = 191,
	POND_KEYBOARD_KEY_KP_E = 192,
	POND_KEYBOARD_KEY_KP_F = 193,
	POND_KEYBOARD_KEY_KP_XOR = 194,
	POND_KEYBOARD_KEY_KP_POWER = 195,
	POND_KEYBOARD_KEY_KP_PERCENT = 196,
	POND_KEYBOARD_KEY_KP_LESS = 197,
	POND_KEYBOARD_KEY_KP_GREATER = 198,
	POND_KEYBOARD_KEY_KP_AMPERSAND = 199,
	POND_KEYBOARD_KEY_KP_DBLAMPERSAND = 200,
	POND_KEYBOARD_KEY_KP_VERTICALBAR = 201,
	POND_KEYBOARD_KEY_KP_DBLVERTICALBAR = 202,
	POND_KEYBOARD_KEY_KP_COLON = 203,
	POND_KEYBOARD_KEY_KP_HASH = 204,
	POND_KEYBOARD_KEY_KP_SPACE = 205,
	POND_KEYBOARD_KEY_KP_AT = 206,
	POND_KEYBOARD_KEY_KP_EXCLAM = 207,
	POND_KEYBOARD_KEY_KP_MEMSTORE = 208,
	POND_KEYBOARD_KEY_KP_MEMRECALL = 209,
	POND_KEYBOARD_KEY_KP_MEMCLEAR = 210,
	POND_KEYBOARD_KEY_KP_MEMADD = 211,
	POND_KEYBOARD_KEY_KP_MEMSUBTRACT = 212,
	POND_KEYBOARD_KEY_KP_MEMMULTIPLY = 213,
	POND_KEYBOARD_KEY_KP_MEMDIVIDE = 214,
	POND_KEYBOARD_KEY_KP_PLUSMINUS = 215,
	POND_KEYBOARD_KEY_KP_CLEAR = 216,
	POND_KEYBOARD_KEY_KP_CLEARENTRY = 217,
	POND_KEYBOARD_KEY_KP_BINARY = 218,
	POND_KEYBOARD_KEY_KP_OCTAL = 219,
	POND_KEYBOARD_KEY_KP_DECIMAL = 220,
	POND_KEYBOARD_KEY_KP_HEXADECIMAL = 221,
		 
	POND_KEYBOARD_KEY_LCTRL = 224,
	POND_KEYBOARD_KEY_LSHIFT = 225,
	POND_KEYBOARD_KEY_LALT = 226,
	POND_KEYBOARD_KEY_LGUI = 227,
	POND_KEYBOARD_KEY_RCTRL = 228,
	POND_KEYBOARD_KEY_RSHIFT = 229,
	POND_KEYBOARD_KEY_RALT = 230,
	POND_KEYBOARD_KEY_RGUI = 231,
	POND_KEYBOARD_KEY_MODE = 257,
	POND_KEYBOARD_KEY_AUDIONEXT = 258,
	POND_KEYBOARD_KEY_AUDIOPREV = 259,
	POND_KEYBOARD_KEY_AUDIOSTOP = 260,
	POND_KEYBOARD_KEY_AUDIOPLAY = 261,
	POND_KEYBOARD_KEY_AUDIOMUTE = 262,
	POND_KEYBOARD_KEY_MEDIASELECT = 263,
	POND_KEYBOARD_KEY_WWW = 264,
	POND_KEYBOARD_KEY_MAIL = 265,
	POND_KEYBOARD_KEY_CALCULATOR = 266,
	POND_KEYBOARD_KEY_COMPUTER = 267,
	POND_KEYBOARD_KEY_AC_SEARCH = 268,
	POND_KEYBOARD_KEY_AC_HOME = 269,
	POND_KEYBOARD_KEY_AC_BACK = 270,
	POND_KEYBOARD_KEY_AC_FORWARD = 271,
	POND_KEYBOARD_KEY_AC_STOP = 272,
	POND_KEYBOARD_KEY_AC_REFRESH = 273,
	POND_KEYBOARD_KEY_AC_BOOKMARKS = 274,
		 
	POND_KEYBOARD_KEY_BRIGHTNESSDOWN = 275,
	POND_KEYBOARD_KEY_BRIGHTNESSUP = 276,
	POND_KEYBOARD_KEY_DISPLAYSWITCH = 277,
	POND_KEYBOARD_KEY_KBDILLUMTOGGLE = 278,
	POND_KEYBOARD_KEY_KBDILLUMDOWN = 279,
	POND_KEYBOARD_KEY_KBDILLUMUP = 280,
	POND_KEYBOARD_KEY_EJECT = 281,
	POND_KEYBOARD_KEY_SLEEP = 282,

    } Pond_KeyboardKey;
`

***

### Keyboard

#### Get Key State
    bool Pond_GetKey(Pond_KeyboardKey _key)
**Checks if passed keyboard key is held down. Will be true when the key is being held down.**
- _key: the keyboard key to check
- return: true if key is pressed, false if not

***

#### Get Key Down
    bool Pond_GetKeyDown(Pond_KeyboardKey _key)
**Checks if passed keyboard key has been pressed down. Does not check for continues pressing down.**
- _key: the keyboard key to check
- return: true if key has been pressed down, false if not or when continuously pressing down

***

#### Get Key Up
    bool Pond_GetKeyDown(Pond_KeyboardKey _key)
**Checks if passed keyboard key has been released after being pressed.**
- _key: the keyboard key to check
- return: true if key has been pressed down, false if not or when continuously pressing down

***

### Mouse

#### Get Mouse Button State
    bool Pond_GetMouseButton(Pond_MouseButton _button)
**Checks if passed mouse button is held down. Will be true when the button is being held down.**
- _key: the mouse button to check
- returns: true if button is pressed, false if not

***

#### Get Mouse Button Down
    bool Pond_GetMouseButtonDown(Pond_MouseButton _button)
**Checks if passed mouse button has been pressed down. Does not check for continues pressing down.**
- _button: the mouse button to check
- returns: true if button is pressed down, false if not or when continuously pressing down

***

#### Get Mouse Button Up
    bool Pond_GetMouseButtonUp(Pond_MouseButton _button)
**Checks if passed mouse button has been released after being pressed.**
- _button: the mouse button to check
- returns: true if button has been released, false if not or if it has not been pressed

***

#### Get Mouse Position On Game Window
    Pond_Vector2Int Pond_GetMousePosition(void)
**Gets the current mouse position relative to the game window's top-left corner.**
- returns: mouse position as Pond_Vector2Int

***

#### Get Mouse Position On Desktop
    Pond_Vector2Int Pond_GetMousePositionDesktop(void)
**Gets the current mouse position relative to the game window's top-left corner. This function is less efficient than Pond_GetMousePosition.**
- returns: mouse position as Pond_Vector2Int

***

#### Set Mouse Position On Game Window
    int Pond_SetMousePosition(int _x, int _y)
**Sets mouse position to passed coordinates relative to the game window.**
- _x: the x coordinate to set the mouse position to
- _y: the y coordinate to set the mouse position to
- returns: 1 if successful

***

#### Set Mouse Position On Desktop
    int Pond_SetMousePosition(int _x, int _y)
**Sets mouse position to passed coordinates relative to the current desktop.**
- _x: the x coordinate to set the mouse position to
- _y: the y coordinate to set the mouse position to
- returns: 1 if successful

***

#### Toggle Cursor
    int Pond_ToggleCursor(bool _toggle)
**Toggles the cursor by passed value. If passed true the cursor is shown, if false the cursor is hidden.**
- _toggle: the boolean value deciding to set the cursor on or off
- returns: 1 if successful1

***

#### Get Cursor Toggle State
    bool Pond_GetCursorToggleState(void)
**Toggles the cursor by passed value. If passed true the cursor is shown, if false the cursor is hidden. Default is true.**
- returns: if cursor is on or off

***

### Controller

#### Get Controller Button State
    bool Pond_GetControllerButton(Pond_ControllerButton _button)
**Checks if passed controller button is held down. Does not check for continues pressing down.**
- _key: the controller button to check
- returns: true if button is pressed, false if not

***

#### Get Controller Button Down
    bool Pond_GetControllerButtonDown(Pond_ControllerButton _button)
**Checks if passed controller button has been pressed down. Does not check for continues pressing down.**
- _button: the mouse button to check
- returns: true if button is pressed, false if not

***

#### Get Controller Button Up
    bool Pond_GetControllerButtonUp(Pond_ControllerButton _button)
**Checks if passed controller button has been released after being pressed.**
- _button: the controller button to check
- returns: true if button is pressed, false if not

***

#### Get Joystick Angle
    double Pond_GetJoyStickAngle(Pond_JoystickIndex _index)
**Gets the angle of joystick with passed index in degrees where 0° is up, 90° right, 180° down and 270° left. (POND_JOYSTICK_INDEX_MAIN or POND_JOYSTICK_INDEX_SECONDARY)**
- _index: the index of the joystick
- returns: angle of joystick in degrees

***

#### Get Joystick Axis Vector
    Pond_Vector2Float Pond_GetJoystickAxisVector(Pond_JoystickIndex _index)
**Gets the current position of joystick with passed index as a Pond_Vector2Float. Example given: {0.5, 0.75}.**
- _index: the index of the joystick (POND_JOYSTICK_INDEX_MAIN or POND_JOYSTICK_INDEX_SECONDARY)
- returns: the current joystick's axis position

***

#### Get Joystick Axis Value
    float Pond_GetJoystickAxisValue(Pond_JoystickAxis _axis, Pond_JoystickIndex _index)
**Gets the current input (-1 to 1) on passed axis of joystick with passed index.**
- _axis: the axis to get the input from (POND_JOYSTICK_AXIS_X or POND_JOYSTICK_AXIS_Y)
- _index: the index of the joystick (POND_JOYSTICK_INDEX_MAIN for left Joystick or POND_JOYSTICK_INDEX_SECONDARY for right Joystick)
- returns: the input of joystick on axis between -1 and 1

***

#### Set Joystick Deadzone Value
    int Pond_SetJoystickDeadzoneValue(unsigned int _value)
**Sets the current joystick deadzone value. Any input less than the deadzone value is not registered. Min for deadzone value is 0, max is 32767 (POND_JOYSTICK_DEADZONE_MAX).**
- _value: the value to set deadzone value to
- returns: 1 if successful

***

#### Get Joystick Deadzone Value
    unsigned int Pond_GetJoystickDeadzoneValue(void)
**Gets the current joystick deadzone value.**
- returns: current joystick deadzone value

***

#### Get Controller Count
    int Pond_GetNumberOfControllers(void)
**Returns the number of Controller registered.**
- returns: number of registered controllers

***

#### Make Controller Rumble
    int Pond_ControllerRumble(int _msduration, float _lowfrequenceintensity, int _highfrequenceintensity)
**When called gives feedback via controller rumble. Any successful call to this function will stop the current rumble effect. Calling this function with 0 intensity stops the current rumble effect.**
- _msduration: the amount of time to rumble in Milliseconds (ms), min is 0 and max is 500
- _lowfrequenceintensity: the intensity of the low frequence rumble, min is 0 and max is 100
- _highfrequenceintensity: the intensity of the high frequence rumble, min is 0 and max is 100
- returns: 1 if successful



