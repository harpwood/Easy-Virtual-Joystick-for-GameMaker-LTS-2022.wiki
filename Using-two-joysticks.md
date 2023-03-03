Let's open the Create event of the `o_vj_controller` object and make the following modifications to the code:

```gml
// Create event
vj_left = new virtual_joystick(display_get_gui_width() * .2, display_get_gui_height() * .7);
vj_right = new virtual_joystick(display_get_gui_width() * .8,  display_get_gui_height() * .7);
```

We specified the x and y position of the left joystick as well to ensure that their positions are mirrored consistently on the screen.

Now that we have modified the Create event, we also need to modify the Step, Draw GUI, and Clean up events of the `o_vj_controller`:

```gml
// Step event
vj_left.step();
vj_right.step();

// Draw GUI event
vj_left.draw_gui();
vj_right.draw_gui();

// Clean up Event
delete vj_left;
delete vj_right;
```

Run the project. You should see now two virtual joysticks on the screen.

Let's integrate the right joystick into the player's movement. To do so, open the Step event of the `o_player` object and modify the code as follows:

```gml
// set a local _speed variable to zero
var _speed = 0;

// Use the last direction if there is no input from the virtual joystick
var _direction = last_direction;
var _angle = last_angle;

	// Get the processed input from the virtual joysticks
	with o_vj_controller
	{
		// The  left virtual joystick gives values between 0.0 and 1.0, so we multiply by the max_speed variable
		_speed = vj_left.speed * other.max_speed;
		
		// If the direction from the left virtual joystick is undefined, keep the last direction
		_direction = vj_left.direction == undefined ? _direction : vj_left.direction;
		
		// If the angle from the right virtual joystick is undefined, keep the last angle
		_angle = vj_right.direction == undefined ? _angle : vj_right.direction;
		
	}
		
/// Apply the speed, direction, and angle to the player object
speed = _speed;
direction = _direction;
image_angle = _angle;

// Save the last direction and angle for the next step
last_direction = direction;
last_angle = _angle;

```

This is a good opportunity to test the implementation on a mobile device. Building and running the example project on a mobile device will allow you to test the multitouch functionality of the virtual  joysticks. If everything is working as expected, you should be able to move the  player in any direction by using the left joystick and rotate the player using the right joystick.

Now is a good time to go beyond the basics!

Previous : [The virtual_joystick constructor](https://github.com/harpwood/Easy-Virtual-Joystick-for-GameMaker-LTS-2022/wiki/The-virtual_joystick-constructor)
Next : [The configuration struct](https://github.com/harpwood/Easy-Virtual-Joystick-for-GameMaker-LTS-2022/wiki/The-configuration-struct)