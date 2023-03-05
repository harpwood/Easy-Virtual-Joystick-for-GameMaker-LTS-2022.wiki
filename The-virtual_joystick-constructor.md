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

The virtual joystick provides four public variables that you can access through an instance of the joystick object:

* `speed` - The output speed of the joystick, which is either 0 or 1, or determined by the magnitude input of `axis_h` and `axis_v` if the `sensitivity` parameter in the configuration struct is enabled.
* `direction` - The determined direction based on the combination of the `axis_h` and `axis_v` inputs.
* `axis_h` - The magnitude of the isolated horizontal axis.
* `axis_v` - The magnitude of the isolated vertical axis.

If your game has a top-down perspective, the speed and direction variables are usually sufficient for controlling the player's movement. However, if your game is a platformer or you want more control over your implementation, you can use the axis_h and axis_v variables to access the isolated horizontal and vertical inputs. This approach is particularly useful for developers who require maximum control over their game's mechanics.

Previous : [Get Started](https://github.com/harpwood/Easy-Virtual-Joystick-for-GameMaker-LTS-2022/wiki/Get-Started)
Next : [Using two joysticks](https://github.com/harpwood/Easy-Virtual-Joystick-for-GameMaker-LTS-2022/wiki/Using-two-joysticks)