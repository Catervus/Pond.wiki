# **Documentation**

## **How to get started**

### Download

1. Go to the main branch and download ReleaseFiles.zip

2. Extract the files inside a folder in which you want your project to be. That folder will be your solution folder.

3. With the "GenerateVS2019Projects.bat" file you can generate a Visual Studio 2019 project with all setup settings and properties as specified in the "premake5.lua" file.

4. You can change the project name by going inside the "premake5.lua" file and: 
- changing the workspace from "YourProject" to your project name (this will be the sulution name) - changing the project from "YourProject" to your project name (this will be the Visual Studio project name) 
- changing the the location from "YourProject" to your project name (this will be the name of the project folder)
Don't forget to save the "premake5.lua" file!

5. Start the "GenerateVS2019Projects.bat" file. It should open a command line and generate your Visual Studio 2019 solution and project.
Lorem Ipsum

***

### How to use Pond
    
For an easy start there is a demo main.c file available.

1. Create a 'C' file with the main function. Declare and initialise 3 functions. These will be the 'Start', 'Update' and 'Draw' function.
2. To initialise Pond call the "Pond_Init" function and pass the Start, Update and Draw functions address. Example given: `Pond_Init(&Init, &Update, &Draw);`
3. To start Pond and open a window call the "Pond_Run" function. Pass the FPS cap (a negative number or 0 will result in no FPS cap), the screen width, height, the window name and if the console window used for debugging should be shown or not. Example given: `Pond_Run(0, SCREEN_WIDTH, SCREEN_HEIGHT, "Pond Window Demo", true);`
4. To use the Pond Audio System call the "Pond_InitAudioSystem" function and pass the given values. This method should be called before the "Pond_Run" function is called.

#### Example main function
    int main(void)
    {
	    Pond_Init(&Init, &Update, &Draw);
	    Pond_InitAudioSystem(24, 10, 20);
	    Pond_Run(0, SCREEN_WIDTH, SCREEN_HEIGHT, "Pond Window Demo", true);
	    return 0;
    }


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

***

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

***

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

***

## **Audio**

### Structs

#### Pond_Sound
    typedef struct Pond_Sound
    {
	    Mix_Chunk* p_audioChunk;
	    int volume;

    } Pond_Sound;
**Pond's data structure of a sound.**

***

#### Pond_Music
    typedef struct Pond_Music
    {
	    Mix_Music* p_musicChunk;
	    int volume;
	    bool loop;

    } Pond_Music;
**Pond's data structure of a piece of music.**

***

### Enums

#### POND_AUDIO_FILE_TYPE
    typedef enum POND_AUDIO_FILE_TYPE
    {
	    POND_AUDIO_FILE_TYPE_WAV = 0,
	    POND_AUDIO_FILE_TYPE_OGG,

    } POND_AUDIO_FILE_TYPE;
**Pond currently supports the sound filetypes WAV and OGG.**

***

#### Initialise Pond Audio System
    int Pond_InitAudioSystem(int _numberofchannels, int _channelvolume, int _musicvolume)
**Initialises the Pond Audio-System and sets settings. Needs to be called before playing sounds and should be called in the main when initialising the framework.**
- _soundchannelcount: amount of channels to open, can be changed later (max defined with POND_SOUND_CHANNELS_MAX)
- _channelvolume: default volume for all soundchannels (range is 0-128), can be changed later
- _musicvolume: default volume for music (range is 0-128), can be changed later
- returns: 1 if successful

***

### Sounds

#### Load Sound
    Pond_Sound* Pond_LoadSound(char* _filepath, POND_AUDIO_FILE_TYPE _filetype, int _volume)
**Loads a sound-file with given filetype and returns a Pond_Sound pointer. Returned pointer is allocated in memory, and should be freed with Pond_FreeSound.**
- _filepath: the filepath of the sound file to load
- _filetype: the filetype of the sound to load (currently supports only WAV- and OGG-files)
- returns: the pointer to allocated Pond_Sound

***

#### Play Sound
    int Pond_PlaySound(Pond_Sound* _p_sound, int _soundchannel)
**Plays passed sound at passed soundchannel.**
- _p_sound: the sound to play
- _soundchannel: the soundchannel to play through
- returns: 1 if successful, 0 if not

***

#### Pond_FreeSound
    int Pond_FreeSound(Pond_Sound* _p_sound)
**Frees allocated Pond_Sound pointer memory space. This HAS TO BE USED to free Pond_Music pointer, in comparison to doing it manually with free().**
- _p_sound: the Pond_Sound pointer to free
- returns: 1 if successful, 0 if not

***

#### Change Sound Volume
    int Pond_ChangeSoundVolume(Pond_Sound* _p_sound, int _value)
**Changes the volume of passed sound by the amount of the passed value. Increases sound's volume if a positive value gets passed and decreases it if a negative value is passed. Volume is clamped between 0 and 128.**
- _p_sound: the sound to change the volume of
- _value: the value by which amount to change the volume
- returns: 1 if successful, 0 if not

***

#### Set Sound Volume
    int Pond_SetSoundVolume(Pond_Sound* _p_sound, int _volume)
**Sets the volume of the passed sound to the passed volume. Volume is clamped between 0-128.**
- _p_sound: the sound to set the volume of
- _volume: the volume to set the sound volume to
- returns: 1 if successful, 0 if not

***

#### Get Sound Volume
    int Pond_GetSoundVolume(Pond_Sound* _p_sound)
**Returns the volume of the passed sound.**
- _p_sound: the sound to get the volume of
- returns: the volume of the sound, returns -1 if an error occurs

***

### Sound-Channel

#### Set Channel Volume
    int Pond_SetChannelVolume(int _soundchannel, int _volume)
**Sets the volume of the passed channel (range is 0-128). Could fail if passed channel index is smaller then 0 or higher then highest channel index. Channel count can be checked with Pond_GetChannelCount().**
- _channelindex: index of the channel to change volume
- _volume: the volume to set the channel volume to
- returns: returns 1 if successful, 0 if not (is the passed index in range of channel count?)

***

#### Get Channel Volume
    int Pond_GetChannelVolume(int _soundchannel)
**Returns the volume of passed channel**
- _soundchannel: index of channel to get volume from
- returns: volume of channel, returns -1 if unsuccessful (is the passed index in range of channel count?)

***

#### Change Channel Volume
    int Pond_ChangeChannelVolume(int _soundchannel, int _value)
**Changes the volume of passed channel by the amount of the passed value. Increases channel's volume if a positive value gets passed and decreases it if a negative value is passed. Volume is clamped between 0 and 128.**
- _soundchannel: the channel to change the volume of
- _value: the value by which amount to change the volume
- returns: 1 if successful, 0 if not (is the passed index in range of channel count?)

***

#### Change All Channel Volumes
    int Pond_ChangeAllChannelVolumes(int _value)
**Changes the volume of all channels by the amount of the passed value. Increases channel's volume if a positive value gets passed and decreases it if a negative value is passed. Volume is clamped between 0 and 128.**
- _value: the value by which amount to change the volume
- returns: 1 if successful, 0 if not (are there channels? Channel count can be checked with Pond_GetChannelCount()

***

#### Pause Channel
    int Pond_PauseChannel(int _soundchannel)
**Pauses the passed channel if playing. Channel can be resumed with Pond_ResumeChannel, or by playing a new sound through this channel.**
- _channelindex: index of channel to pause
- returns: 1 if successful, 0 if not (is the passed index in range of channel count?)

***

#### Pause All Channels
    int Pond_PauseAllChannels(void)
**Pauses all playing sound-channels.**
- returns: 1 if successful, 0 if not (are there channels? Channel count can be checked with Pond_GetChannelCount()

***

#### Resume Channel
    int Pond_ResumeChannel(int _soundchannel)
**Resumes the passed sound-channel.**
- _soundchannel: index of channel to resume
- returns: 1 if successful, 0 if not (is the passed index in range of channel count?)

***

#### Resume All Channels
    int Pond_ResumeAllChannels(void)
**Resumes all sound-channels.**
- returns: 1 if successful, 0 if not (is the passed index in range of channel count?)

***

#### Stop Channel
    int Pond_StopChannel(int _soundchannel)
**Stops a playing channel. Unlike Pond_PauseChannel a stopped channel can't be resumed other then by playing a new sound in that channel.**
- _soundchannel: index of channel to stop
- returns: 1 if successful, 0 if not (is the passed index in range of channel count?)

***

#### Stop All Channels
    int Pond_StopAllChannels(void)
**Stops all playing channels. Unlike Pond_PauseChannel a stopped channel can't be resumed other then by playing a new sound in that channel.**
- returns: 1 if successful, 0 if not (is the passed index in range of channel count?)

***

#### Is Channel Paused
    int Pond_IsChannelPaused(int _soundchannel)
**Returns if the passed channel is paused or not.**
- _soundchannel: the index of the channel that is checked if it's paused or not
- returns: 1 if channel is paused, 0 if not, -1 if something went wrong (is the passed index in range of channel count?)

***

#### Set Channel Count
    int Pond_SetChannelCount(int _numberofchannels)
**Sets the amount of sound-channels. If count is higher than previously opened channels, new channels are opened. If count is smaller then obsolete channels are closed and freed.**
- _soundchannelcount: new count of sound-channels (max defined with POND_SOUND_CHANNELS_MAX)
- returns: 1 if successful

***

#### Get Channel Count
    int Pond_GetChannelCount(void)
**Returns the amount of open sound-channels.**
- returns: sound-channel count

***

#### Terminate All Channels
    int Pond_TerminateAllChannels(void)
**Terminates all open sound-channels. Afterwards open sound-channel count will be 0 since no channel is open anymore.**
- returns: 1 if successful.

***

### Music

#### Load Music
    Pond_Music* Pond_LoadMusic(char* _filepath, POND_AUDIO_FILE_TYPE _filetype, int _volume, bool _loop)
**Loads a music file with given filetype and returns a Pond_Music pointer. Returned pointer is allocated in memory, can be freed with Pond_FreeMusic.**
- _filepath: the filepath
- _filetype: the filetype of the sound to load
- _volume: the volume of the loaded music (can be changed later)
- _loop: if the music should loop or not (can be changed later)
- returns: the pointer to allocated Pond_Music

***

#### Play Music
    int Pond_PlayMusic(Pond_Music* _p_music)
**Plays passed music through the music channel. Other music that is currently played will stop.**
- _p_music: the music to play
- returns: 1 if successful, 0 if not

***

#### Free Music
    int Pond_FreeMusic(Pond_Music* _p_music)
**Frees allocated Pond_Music pointer memory space. This HAS TO BE USED to free Pond_Music pointer, in comparison to doing it manually with free().**
- _p_music: the pointer to free
- returns: 1 if successful, 0 if not

***

#### Set Music Loop
    int Pond_SetMusicLoop(Pond_Music* _p_music, bool _loop)
**Sets the passed music's loop setting by passed bool**
- _p_music: the music to configure loop setting
- _loop: the bool value to change music's loop setting to
- returns: 1 if successful, 0 if not

***

#### Set Music Volume
    int Pond_SetMusicVolume(Pond_Music* _p_music, int _volume)
**Sets the volume of the passed music to the passed volume. Volume is clamped between 0-128.**
- _p_music: the sound to set the volume of
- _volume: the volume to set the sound volume to
- returns: 1 if successful, 0 if not

***

#### Change Music Volume
    int Pond_ChangeMusicVolume(Pond_Music* _p_music, int _value)
**Changes the volume of passed music by the amount of the passed value. Increases music's volume if a positive value gets passed, and decreases it if a negative value is passed. Volume is clamped between 0 and 128.**
- _p_music: the music to change the volume of
- _value: the value by which amount to change the volume
- returns: 1 if successful, 0 if not

***

#### Get Music Volume
    int Pond_GetMusicVolume(Pond_Music* _p_music)
**Returns the volume of the passed music.**
- _p_music: the music to get the volume from
- returns: the volume of the music, returns -1 if an error occurs

***

#### Set Music Channel Volume
    int Pond_SetMusicChannelVolume(int _volume)
**Sets the volume of the music channel. Volume is clamped between 0-128.**
- _volume: the volume to set the music channel's volume to
- returns: 1 if successful

***

#### Change Music Channel Volume
    int Pond_ChangeMusicChannelVolume(int _value)
**Changes the volume of the music channel by the amount of the passed value. Increases music channel's volume if a positive value gets passed and decreases it if a negative value is passed. Volume is clamped between 0 and 128.**
- _value: the value by which amount to change the volume
- returns: 1 if successful

***

#### Get Music Channel Volume
    int Pond_GetMusicChannelVolume(void)
**Returns the volume of the music channel.*
- returns: volume of music channel

***

#### Get Mediate Music Volume
    int Pond_GetMusicCombinedVolume(Pond_Music* _p_music)
**Returns the volume which is played and results from the volume of the music that is being played and that of the music channel.**
- returns: the actual music volume which is being played, returns -1 if an error occured

***

#### Pause Music
    int Pond_PauseMusic(void)
**Pauses current playing music. music can be resumed with Pond_ResumeMusic().**
- returns: 1 if successful

***

#### Resume Music
    int Pond_ResumeMusic(void)
**Pauses current playing music. music can be resumed with Pond_ResumeMusic().**
- returns: 1 if successful, 0 if there is no paused music

***

#### Stop Music
    int Pond_StopMusic(void)
**Stops the current playing Music. Music cannot be resumed (use Pond_PauseMusic() to pause music).**
- returns: 1 if successful

***

#### Is Music Playing
    int Pond_IsMusicPlaying(void)
**Checks if there is music playing.**
- returns: 1 if there is music playing, 0 if not

***

#### Is Music Paused
    int Pond_IsMusicPaused(void)
**Checks if there is music paused.**
- returns: 1 if there is music paused, 0 if not

***

## **Random**

#### Set Random Seed
    int Pond_SetRandomSystemSeed(unsigned int _seed)
**Sets the seed used by the random system to generate random values. The default seed is set with time.**
- _seed: the seed to use
- returns: 1 if successful

***

#### Get Random Int
    int Pond_GetRandomInt(int _min, int _max)
**Gets a random integer value in between the passed min and max values. (Min and max values are INCLUSIVE)**
- _min: the min of the random value range (inclusive)
- _max: the max of the random value range (inclusive)
- returns: random int value

***

#### Get Random Float
    int float Pond_GetRandomFloat(float _min, float _max)
**Gets a random float value in between the passed min and max values. (Min and max values are INCLUSIVE)**
- _min: the min of the random value range (inclusive)
- _max: the max of the random value range (inclusive)
- returns: random float value

***

## Window

### Enums

#### Window Mode
    typedef enum Pond_WindowMode
    {
	    POND_WINDOW_MODE_WINDOWED = 0,
	    POND_WINDOW_MODE_FULLSCREEN,
	    POND_WINDOW_MODE_FULLSCREEN_WINDOWED,

    } Pond_WindowMode;
**Different window modes**

***

### Window Size

#### Set Window Size
    int Pond_SetWindowSize(int _width, int _height)
**Sets the window's size to the passed values.**
- _width: value to set the window's width to
- _height: value to set the window's height to
- returns: 1 if successful

***

#### Get Window Size
    Pond_Vector2Int Pond_GetWindowSize(void)
**Returns the window's current size as Pond_Vector2Int.**
- returns: window's size as Pond_Vector2Int

***

#### Set Window Resizable
    int Pond_SetWindowResizable(bool _flag)
**Sets if the window should be resizable or not.**
- _flag: true to make window resizable, false to make window NOT resizable
- returns: 1 if successful

***

### Window Mode

#### Set Window Mode
    int Pond_SetWindowMode(Pond_WindowMode _windowmode)
**Sets the window mode to passed mode. (POND_WINDOW_MODE_WINDOWED, POND_WINDOW_MODE_FULLSCREEN or POND_WINDOW_MODE_FULLSCREEN_WINDOWED)**
- _windowmode: mode to set window mode to
- returns: 1 if successful

***

#### Minimize Window
    int Pond_MinimizeWindow(void)
**Minimizes the window.**
- returns: 1 if successful

***

#### Maximize Window
    int Pond_MaximizeWindow(void)
**Maximizes the window.**
- returns: 1 if successful

***

### Window Position

#### Set Window Pos
    int Pond_SetWindowPos(int _x, int _y)
**Sets the window's position on screen to passed values. Bounds of possible position are the combined bounds of all screens.**
- _x: the x-pos to set the window's position to
- _y: the y-pos to set the window's position to
- returns: 1 if successful

***

#### Get Window Pos
    Pond_Vector2Int Pond_GetWindowPos(void)
**Gets the windows current position as Pond_Vector2Int.**
- returns: windows current position

***

### Window Misc

#### Set Window Title
    int Pond_SetWindowTitle(char* _title)
**Sets the window title to passed char pointer (array).**
- _title: title to set the window title to
- returns: 1 if successful

***

#### Get Window Title
    char* Pond_GetWindowTitle(void)
**Gets the current window title.**
- returns: current window title as char pointer

***

#### Set Window Icon
**Currently not supported.**

***

#### Toggle Window Border
    int ToggleWindowBorder(bool _toggle)
**Sets if the window border should be visible or not to passed value.**
- _toggle: true to show border, false to hide border
- returns: 1 if successful
    
***

## **Text Rendering**

### Structs

#### Font
    typedef struct Pond_Font
    {
	    TTF_Font* p_fontData;
	    SDL_Texture* p_textureData;
	    SDL_Rect glyphs[POND_FONT_MAX_GLYPHS];

    } Pond_Font;
**Struct representing a font object**

***

#### Load Font
    Pond_Font* Pond_LoadFont(char* _filepath)
**Loads the passed font file, allocates memory for a Pond_Fond variable and returns pointer to it. Free Pond_Fond pointer with Pond_DeleteFont.**
- _filename: filepath of the font file to load
- returns: pointer to a Pond_Font

***

#### Delete Font
    int Pond_DeleteFont(Pond_Font* _p_font)
**Frees a Pond_Font from memory. Afterwards pointer pointing to that memory can be nulled. This function should to be used over using free() manually in order to free all allocated memory properly.**
- _p_font: the Pond_Font to delete
- returns: 1 if successful

***

#### Draw Text
    int Pond_DrawText(char* _p_text, int _x, int _y, Pond_Colour _colour, float _xscale, float _yscale, Pond_Font* _p_font)
**Draws passed text with passed settings and with passed font. For more options use Pond_DrawTextAdvanced.**
- _p_text: the text to draw
- _x: x pos to draw text at
- _y: y pos to draw text at
- _colour: colour to draw text with
- _xscale: x scale to draw text with
- _yscale: y scale to draw text with
- _p_font: font to draw text with
- returns: 1 if successful

***

#### Draw Text Advanced
    int Pond_DrawTextAdvanced(char* _p_text, int _x, int _y, Pond_Colour _colour, float _xscale, float _yscale, Pond_Font* _p_font, int _rotationangle, Pond_Vector2Int _rotationanchor)
**Draws passed text with passed advanced settings and with passed font. For less options use Pond_DrawText.**
- _p_text: text to draw
- _x: x pos to draw text at
- _y: y pos to draw text at
- _colour: colour to draw text with
- _xscale: x scale to draw text with
- _yscale: y scale to draw text with
- _p_font: font to draw text with
- _rotationangle: angle at which to draw text
- _rotationanchor: anchor of the rotation, 0|0 is top left of the text
- returns: 1 if successful

***

#### Draw Text Special
    int Pond_DrawTextSpecial(char* _p_text, int _x, int _y, Pond_Colour _colour, float _xscale, float _yscale, Pond_Font* _p_font, int _rotationangles[], Pond_Vector2Int _rotationanchors[])
**Draws passed text with passed font and each character with corresponding angle around anchor.**
- _p_text: text to draw
- _x: x pos to draw text at
- _y: y pos to draw text at
- _colour: colour to draw text with
- _xscale: x scale to draw text with
- _yscale: y scale to draw text with
- _p_font: font to draw text with
- _rotationangle: angles at which to draw each character
- _rotationanchor: anchor at which to rotate each character
- returns: 1 if successful

***

#### Get Text Dimensions
Pond_Vector2Int Pond_GetTextDimensions(char* _p_text, Pond_Font* _p_font)
**Gets dimensions of passed text with passed font as Pond_Vector2Int.**
- _p_text: text of which to get the dimensions from
- _p_font: font of the text of which to get the dimensions from
- returns: dimensions of passed text with font

***

## FPS

#### Get Current FPS
**Gets the current FPS.**
- returns: FPS as int value

***

#### Set FPS Cap
    int Pond_SetFPSCap(int _fpscap)
**Sets the FPS cap starting from next frame.**
- _fpscap: value to cap FPS at
- returns: 1 if successful

***

#### Get FPS Cap
    int Pond_GetFPSCap(void)
**Gets the current FPS cap. If FPS cap is changed on the same frame, it has not updated yet and thus this function will return the old FPS cap.**
- returns: FPS cap as int value

***

#### Get Delta Time
    double Pond_GetDeltaTime(void)
**Gets the delta time. (Time that has passed since last frame).**
- returns: delta time as double value

***

## Random

#### Set Random System Seed
    Pond_SetRandomSystemSeed(unsigned int _seed)
**Sets the seed used by the random system to generate random values. The default seed is set with internal clock.**
- _seed: the seed to use
- returns: 1 if successful

***

#### Get Random Int
    int Pond_GetRandomInt(int _min, int _max)
**Gets a random integer value in between the passed min and max values. Min and max values are INCLUSIVE.**
- _min: the min of the random value range (inclusive)
- _max: the max of the random value range (inclusive)
- returns: random int value

***

#### Get Random Float
    int Pond_GetRandomFloat(float _min, float _max)
**Gets a random float value in between the passed min and max values. Min and max values are INCLUSIVE.**
- _min: the min of the random value range (inclusive)
- _max: the max of the random value range (inclusive)
- returns: random float value

***






























