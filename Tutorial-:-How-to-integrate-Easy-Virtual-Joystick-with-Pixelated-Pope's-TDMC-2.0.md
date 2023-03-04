By combining the power of the amazing [Top-Down Movement & Collision (TDMC 2.0)](https://pixelatedpope.itch.io/tdmc) extension by Pixelated Pope with [Easy Virtual Joystick](https://harpwood.itch.io/easy-virtual-joystick-for-gamemaker-lts-2022), you can take your mobile game to the next level. Follow this tutorial to seamlessly integrate the joystick with TDMC 2.0 and enhance your player's experience.

Open the TDMC 2.0 example project in GameMaker. Create an object and name it `o_vj_controller`. Put this object into both rooms `rmTileDemo` and `rmObjectDemo`. Add the events Create, Step, Draw GUI and Clean up. Add this code to `o_vj_controller` : 
```gml
// Create event
vj_left = new virtual_joystick();

//Step event
vj_left.step();

//Draw GUI event
vj_left.draw_gui();

//Clean up event
delete vj_left;
```

Run the project, you should see the virtual joystick in the bottom left area.
Open the `objPlayer` object.

In the [Get Started](https://github.com/harpwood/Easy-Virtual-Joystick-for-GameMaker-LTS-2022/wiki/Get-Started) section, we used the virtual joystick's speed and direction output values to control the player's movement. However, if you're using the joystick with other solutions like TDMC or your own implementation, you may want to access the axis_h and axis_v variables instead. These variables provide the horizontal and vertical inputs in isolation for each axis, which can be useful in certain scenarios. 
So, go to User Event 0 and write the following, on the top before any other line of code : 
```gml
readVJ = function() {
	with o_vj_controler
	{
		var _h = vj_left.axis_h;
		var _v = vj_left.axis_v;
		var _dist = point_distance(0,0,_h,_v);
	}
	return {h: _h, v: _v, dist: _dist, pressed: _dist > 0}
}
```
Next find the function readInput. It looks like this : 
```gml
readInput = function() {
	var _input = {factor: 0, h: 0, v: 0}
```

Under the `var _input = {factor: 0, h: 0, v: 0}` line add the following code : `var _vj = readVJ();`

It should look like this with the next lines of code:

```gml
var _vj = readVJ();
var _dpad = readDpad();
var _analog = readAnalog();
var _arrow = readArrows();
```

After those lines of code, add the following : 

```gml
if(_vj.pressed) {
	_input.factor = min(_vj.dist, 1);
	_input.h = _vj.h;
	_input.v = _vj.v;
}
```
Now run the project again. You should be able to use the virtual joystick to move the player.

![](https://raw.githubusercontent.com/harpwood/Easy-Virtual-Joystick-for-GameMaker-LTS-2022/main/assets/TDMC.gif)
