This script takes in four optional arguments: the x and y position of the joystick, a configuration, and a skin struct.

```gml
/**
 * Creates a new virtual joystick with the specified configuration, skin and position.
 *
 * @constructor
 * @param {number} _x - The x-coordinate position of the joystick on the GUI layer.
 * @param {number} _y - The y-coordinate position of the joystick on the GUI layer.
 * @param {struct} configuration - The configuration object for the joystick (see example structs above).
 * @param {struct} skin - The skin object for the joystick (see example structs above).
 */
function virtual_joystick(_x = undefined, _y = undefined, configuration = undefined, _skin = undefined) constructor {
```

We will explore the structs in detail later. For now, let's focus on the joystick's x and y position. If we don't provide an x and y position,  the script will attempt to determine the optimal position in the bottom  left area of the game window. Therefore, if we want to add a second  joystick that isn't in the same position as the first one, we must  specify where to place it. Keep in mind that the drawing occurs in the  Draw GUI event, so the position should be specific to this event.

The `virtual_joystick()` script serves as a [constructor](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Structs.htm) that  creates and initializes an object with its own set of properties and  methods. This allows us to have multiple instances of the joystick with  different configurations and positions, working independently from each other. Each instance is a specific occurrence of the object with its own set of properties and methods. You can add as many instances of the  joystick script as you want, allowing you to have multiple joysticks on  the screen.

Previous : [Get Started](https://github.com/harpwood/Easy-Virtual-Joystick-for-GameMaker-LTS-2022/wiki/Get-Started)
Next : [Using two joysticks](https://github.com/harpwood/Easy-Virtual-Joystick-for-GameMaker-LTS-2022/wiki/Using-two-joysticks)