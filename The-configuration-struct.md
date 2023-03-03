Let's take a closer look at the 3rd argument of the `virtual_joystick` constructor, the configuration struct. To explore this further, head  over to the 'Easy Virtual Joystick' folder in the asset browser and find the `easy_virtual_joystick_scripts` script file. Within this file, you'll find the `virtual_joystick_example_structs()` function which contains example configuration structs that you can use for your own virtual joystick implementation.

Among other structs, you will find the `vj_config`:

```gml
//example struct of a single virtual joystick
	vj_config = {
		// enabled: (bool) Boolean value indicating if the joystick is enabled and visible or not
		enabled : true,							
		// control_button: (number) The mouse button that starts user interaction with the joystick
		control_button : mb_left,	
		// snap_lock: (bool) Boolean value that determines if the snap mode can be changed
		snap_lock : false,
		// snap: (int64) The mode in which the knob will snap on various directions
		snap : snap_mode.NO_SNAP,
		// snap_tolerance: (number) Determines the strength of the snap action
		snap_tolerance : 7.5,
		// joystick_tolerance_modifier: (number) Controls the maximum distance between the knob and the base of joystick
		joystick_tolerance_modifier : .6,
		// axis_deadzone: (number) Axis deadzone, similar to analog joysticks
		axis_deadzone : 0.25,
		// mode: (int64) Determines how the joystick will be used, FIXED (on position) or INVOKABLE (not on fixed position)
		mode : virtual_joystick_mode.FIXED,	
		// visible_invokable: (bool) Boolean value indicating if the INVOKABLE joystick will be visible and positioned at last interaction position
		visible_invokable : true,
		// sensitivity: (bool) Boolean value indicating if the output speed will range from 0.0 to 1.0 or immediately goes from 0 to 1
		sensitivity : true,
		// linear_interpolation: (bool) Boolean value that determines if the transition between speed will be smooth
		linear_interpolation: true,
		
		// Linear interpolation modifiers
		// Determines how much linear interpolation to apply when accelerating
		lerp_acceleration: 0.05, 
		// Determines how much linear interpolation to apply when decelerating (applying friction)
		lerp_friction: 0.05, 
		
		// ignore: (object) The parent (usually UI) object that will not trigger the INVOKABLE joystick if user interacts with its childer (UI) objects
		ignore : o_ignore,	
		
		
		// Effective are of the INVOKABLE joystick
		// ea_left: (number) Left rectangle area of effect of the INVOKABLE joystick
		ea_left : 0,
		// ea_top: (number) Top rectangle area of effect of the INVOKABLE joystick
		ea_top : 0,
		// ea_right: (number) Right rectangle area of effect of the INVOKABLE joystick
		ea_right : display_get_gui_width(),		
		// ea_bottom: (number) Bottom rectangle area of effect of the INVOKABLE joystick
		ea_bottom :  display_get_gui_height()		
		
	/**
		For the example's sake, the approach of using display_get_gui_width 
		and display_get_gui_height makes this code resolution agnostic.
		However, when creating your own virtual joystick, it is recommended to update 
		the values for the effective area of the INVOKABLE joystick to match your resolution.
	**/
	}
```

Before creating the joystick, you can modify the joystick configuration  struct to customize its behavior according to your needs. However, you  can still access and modify these parameters at any time after creating  the joystick. For instance, if you want to temporarily disable the  joystick without deleting it, you can access the `enabled` parameter as shown below:

```gml
vj_left.config.enabled = false;
```

This can be useful in situations where you need to temporarily disable joystick input, such as during a cutscene or a menu.

Now, let's explore the parameters of the struct one-by-one.

###### config.enabled

```gml
// enabled: (bool) Boolean value indicating if the joystick is enabled and visible or not
enabled : true,
```

This parameter is self-explanatory. If you need to temporarily remove  the joystick without deleting it, set it to false. However, please note  that if this parameter is set to false, the joystick will not be visible on the screen.

###### config.control_button

```gml
// control_button: (number) The mouse button that starts user interaction with the joystick
control_button : mb_left,
```

The `control_button` variable in the configuration struct  specifies the mouse button that starts the user interaction with the  joystick. By default, it's set to `mb_left`, which means that the user can interact with the joystick by clicking the left mouse button (or tapping the screen).  However, in the highly unlikely event that you do need to use another  mouse button, you can specify the appropriate constant from GameMaker's `mouse_button` constant, such as `mb_right` for the right mouse button or `mb_middle` for the middle mouse button.

###### config.snap_lock

```
// snap_lock: (bool) Boolean value that determines if the snap mode can be changed
snap_lock : false,
```

The `snap_lock` variable in the configuration struct is a  Boolean value that controls whether the snap mode can be changed after the joystick has been created. By default, it is set to `false`, which means that the developer can freely switch between snap modes at any time. However, setting it to `true` means that the snap mode cannot be changed without deleting and recreating the joystick. This option can help optimize performance by avoiding unnecessary recalculations of snap mode settings.

###### config.snap

```gml
// snap: (int64) The mode in which the knob will snap on various directions
snap : snap_mode.NO_SNAP,
```

The snap parameter in the configuration struct specifies the mode in which the joystick knob will snap to various directions. There are four enumerated snap modes available: `snap_mode.NO_SNAP`, `snap_mode.DIR_4`, `snap_mode.DIR_8`, and `snap_mode.SMOOTH`.

When snap is set to `snap_mode.NO_SNAP`, the joystick knob moves freely without snapping to any particular direction. If snap is set to `snap_mode.DIR_4`  or `snap_mode.DIR_8`, the knob snaps to the nearest 4 or 8 directions, respectively.  Finally, if snap is set to `snap_mode.SMOOTH`, the knob's 8-directional  movement is smoothed out resulting in a smooth 8-directional snap with a tolerance of `config.snap_tolerance` (see below).

###### config.snap_tolerance

```gml
// snap_tolerance: (number) Determines the strength of the snap action
snap_tolerance : 7.5,
```

The `snap_tolerance` parameter in the configuration struct determines the strength of the snap action when `snap` is set to `snap_mode.SMOOTH`. This parameter controls the tolerance of the joystick's knob position to the snap angle.

A smaller `snap_tolerance` value results in a stronger snap action, meaning the knob will snap to a direction more quickly and precisely. Conversely, a larger `snap_tolerance` value results in a weaker snap action, meaning the knob will snap to a direction more slowly and with more tolerance.

In summary, `snap_tolerance` is used to fine-tune the behavior of the joystick when `snap` is set to `snap_mode.SMOOTH`.

###### config.joystick_tolerance_modifier

```gml
// joystick_tolerance_modifier: (number) Controls the maximum distance between the knob and the base of joystick
joystick_tolerance_modifier : .6,
```

The `joystick_tolerance_modifier` parameter in the configuration struct controls the maximum distance between the joystick knob and the base of the joystick. The larger the joystick_tolerance_modifier, the further the knob can be moved from the base.

###### config.axis_deadzone

```gml
// axis_deadzone: (number) Axis deadzone, similar to analog joysticks
axis_deadzone : 0.25,
```

The `axis_deadzone` parameter in the configuration struct is used to set the deadzone for the joystick axis. Similar to analog joysticks, this parameter specifies a value between 0 and 1 that determines the minimum magnitude that must be reached before the joystick axis is considered active.

If the magnitude of the joystick axis is less than `axis_deadzone`, then the joystick is considered to be in the deadzone and no movement will be registered. For example, if `axis_deadzone` is set to 0.25, any joystick axis input with a magnitude less than 0.25 will not be registered.

It's worth noting that the maximum magnitude of the joystick axis is always 1.0.

###### config.mode

```gml
// mode: (int64) Determines how the joystick will be used, FIXED (on position) or INVOKABLE (not on fixed position)
mode : virtual_joystick_mode.FIXED,
```

The `mode` parameter in the configuration struct specifies how the joystick will be used. It is an enumerated type and has two possible values: `virtual_joystick_mode.FIXED` and `virtual_joystick_mode.INVOKABLE`.

When `mode` is set to `virtual_joystick_mode.FIXED`, the joystick will stay in a fixed position on the screen. The user can touch and interact with the joystick, but it will always be in the same location.

On the other hand, when `mode` is set to `virtual_joystick_mode.INVOKABLE`, the joystick is not fixed in position and can be dynamically invoked at the touch position within an effective area. In this mode, the joystick is not always visible on the screen and will only appear when the user  touches within the effective area* (*see the last parameters of the struct).

###### config.visible_invokable

```gml
// visible_invokable: (bool) Boolean value indicating if the INVOKABLE joystick will be visible and positioned at last interaction position
visible_invokable : true,
```

The `visible_invokable` parameter in the configuration struct is a boolean value that determines whether the INVOKABLE joystick will be visible and positioned at the last interaction position.

If `visible_invokable` is set to `true`, the INVOKABLE joystick will be visible and will appear at the position of the last user interaction. If set to `false`, the joystick will not be visible when not in use.

This parameter is only relevant when the `mode` parameter is set to `virtual_joystick_mode.INVOKABLE`. If `mode` is set to `virtual_joystick_mode.FIXED`, then `visible_invokable` has no effect.

###### config.sensitivity

```gml
// sensitivity: (bool) Determines if the output speed will range from 0-1 based on knob position, or immediately go to 1 if the deadzone is exceeded
sensitivity : true,
```

If `sensitivity` is set to `true`, the magnitude of the joystick axis will vary from 0.0 to 1.0 based on the position of the knob. If `sensitivity` is set to `false`, the magnitude of the joystick axis will immediately go from 0 to 1 as soon as the knob position exceeds the deadzone.

###### config.linear_interpolation

```gml
// linear_interpolation: (bool) Boolean value that determines if the transition between speed will be smooth
linear_interpolation: true,
```

The linear_interpolation parameter in the configuration struct determines whether the joystick speed levels transition will be smooth or not. If linear_interpolation is set to true, the joystick will interpolate its speed smoothly between levels, independent of the sensitivity parameter. However, if linear_interpolation is set to false, the joystick speed level transition will be abrupt, immediately jumping to a new level when the joystick crosses the deadzone threshold.

It is worth noting that if the user releases the joystick knob while linear_interpolation is enabled, the joystick will gradually slow down until it comes to a complete stop, simulating a frictional force.

Developers should disable linear_interpolation if they wish to handle acceleration and friction themselves.

###### config.lerp_acceleration - config.lerp_friction

```gml
// Linear interpolation modifiers
// Determines how much linear interpolation to apply when accelerating
lerp_acceleration: 0.05, 
// Determines how much linear interpolation to apply when decelerating (applying friction)
lerp_friction: 0.05,
```

These parameters control the amount of linear interpolation that is applied when the virtual joystick is accelerating or decelerating due to user input. Linear interpolation is a way of smoothing out movement transitions, so that movements appear more fluid and less jerky.

The `lerp_acceleration` parameter determines how much linear interpolation is applied when the virtual joystick is accelerating. A lower value means that movements will be more smoothed out, while a higher  value means that movements will be more abrupt.

The `lerp_friction` parameter determines how much linear interpolation is applied when the virtual joystick is decelerating (i.e. when friction is applied to slow down movement). Again, a lower value means smoother movements, while a higher  value means more abrupt movements.

If `linear_interpolation` is set to false, then the `lerp_acceleration` and `lerp_friction` parameters will have no effect, as there will be no smoothing of the  joystick's movement when accelerating or decelerating. In this case, the joystick's movement will be more abrupt and less smooth.

###### config.ignore

```gml
// ignore: (object) The parent (usually UI) object that will not trigger the INVOKABLE joystick if user interacts with its childer (UI) objects
ignore : o_ignore,
```

`ignore` is a mandatory parameter that you must use to  specify the parent object (usually a UI object) that will not trigger  the INVOKABLE joystick if the user interacts with its children (UI  objects). For example, if you have a UI panel with buttons, you can  specify that panel as the `ignore` object to prevent the  joystick from triggering when the user touches the buttons. This can  help improve the user experience by making it easier to interact with UI elements without accidentally triggering the joystick. The `o_ignore` object is provided in the Easy Virtual Joystick extension package, but feel free to use your own UI parent object.

###### config.ea_left - config.ea_top - config.a_right - config.ea_bottom

```gml
// Effective are of the INVOKABLE joystick
// ea_left: (number) Left rectangle area of effect of the INVOKABLE joystick
ea_left : 0,
// ea_top: (number) Top rectangle area of effect of the INVOKABLE joystick
ea_top : 0,
// ea_right: (number) Right rectangle area of effect of the INVOKABLE joystick
ea_right : display_get_gui_width(),		
// ea_bottom: (number) Bottom rectangle area of effect of the INVOKABLE joystick
ea_bottom :  display_get_gui_height()		
		
/**
    For the example's sake, the approach of using display_get_gui_width 
    and display_get_gui_height makes this code resolution agnostic.
    However, when creating your own virtual joystick, it is recommended to update 
    the values for the effective area of the INVOKABLE joystick to match your resolution.
**/	
```



The `ea_left`, `ea_top`, `ea_right`, and `ea_bottom` parameters in the  configuration struct determine the effective area of the INVOKABLE  joystick. This means that any input detected outside of this area will  be ignored. In the  example struct provided, the display_get_gui_width and  display_get_gui_height functions are used to make the code resolution agnostic. However, it is  recommended to update these values when you create the joystick.

It's important to keep in mind that these parameters are only effective  for the INVOKABLE joystick and that the FIXED position joystick always  has its effective area centered on its fixed position.



Having explored all the parameters of the `vj_config` struct, we can now apply this configuration to the left joystick in the `o_vj_controller` object. This can be achieved with the following code:

```gml
vj_left = new virtual_joystick(display_get_gui_width() * .2, display_get_gui_height() * .7, vj_config);
```

Feel free to experiment with the values of the vj_config struct to  fine-tune the behavior of the joystick to your liking. You can tweak each parameter and run the example project to see how it affects the  joystick's behavior. Don't be afraid to play around and find the perfect configuration for your project.



##### Using the configuration struct with 2 joysticks

If you want to experiment with two INVOKABLE joysticks, it's important to note that their areas of effect should not overlap each other, otherwise, the joysticks may interfere with each other's input detection. In this case, you can use `vj_1_config` and `vj_2_config` instead of `vj_config`, as their areas of effect do not overlap.

```gml
// Example struct of the left virtual joystick
	vj_1_config = {
		
		enabled : true,
		control_button : mb_left,
		snap_lock : false,
		snap : snap_mode.NO_SNAP,
		snap_tolerance : 7.5,
		joystick_tolerance_modifier : .6,
		axis_deadzone : 0.25,
		mode : virtual_joystick_mode.INVOKABLE,
		visible_invokable : true,
		sensitivity : true,
		linear_interpolation : true,
		ignore : o_ignore,
		
		ea_left : 0,
		ea_top : 0,
		ea_right : display_get_gui_width() * .5,
		ea_bottom :  display_get_gui_height()
		
		// For this specific joystick, the effective area is set to cover the 
		// left half of the screen (up to 50% of the screen width) and the entire screen height.

	}
	
	// Example struct of the right virtual joystick
	vj_2_config = {

		enabled : true,
		control_button : mb_left,
		snap_lock : false,
		snap : snap_mode.NO_SNAP,
		snap_tolerance : 7.5,
		joystick_tolerance_modifier : .6,
		axis_deadzone : 0.25,
		mode : virtual_joystick_mode.INVOKABLE,
		visible_invokable : true,
		sensitivity : true,
		linear_interpolation : true,
		ignore : o_ignore,
		
		ea_left : display_get_gui_width * .5 + 1,
		ea_top : 0,
		ea_right : display_get_gui_width(),
		ea_bottom :  display_get_gui_height()
		
		// For this specific joystick, the effective area is set to cover the 
		// left half of the screen (up to 50% of the screen width) and the entire screen height.
	}

// o_vj_controller Create event
vj_left = new virtual_joystick(display_get_gui_width() * 0.2, display_get_gui_height() * 0.7, vj_1_config);
vj_right = new virtual_joystick(display_get_gui_width() * 0.8, display_get_gui_height() * 0.7, vj_2_config);
```

Using different configurations for each virtual joystick allows you to have greater control and flexibility in customizing every aspect of  the behavior of each joystick independently.

If no configuration struct is supplied, the virtual joystick object will be initialized with default values. Alternatively, you can provide a  configuration struct with only the parameters you want to change, and the remaining parameters will be automatically set to their default values. For example, you can create a virtual joystick object with a specific mode and interpolation setting like this:

```gml
vj_left = new virtual_joystick(,,{mode : virtual_joystick_mode.INVOKABLE, linear_interpolation : false};
```

Previous : [Using two joysticks](https://github.com/harpwood/Easy-Virtual-Joystick-for-GameMaker-LTS-2022/wiki/Using-two-joysticks)
Next : [The skin struct](https://github.com/harpwood/Easy-Virtual-Joystick-for-GameMaker-LTS-2022/wiki/The-skin-struct)