# lama (By KingofGamesYami)
A rewrite of the [original](http://www.computercraft.info/forums2/index.php?/topic/13919-lama-location-aware-movement-api-v14/) by [Sangar](http://www.computercraft.info/forums2/index.php?/user/15955-sangar/)

Want to just install lama? Try this:
```
pastebin run vyBeH8ZV lama
```
or, if you already have the installer, run it with "lama" as an argument (without quotes).

### Files and Directories
* /.lama/ - _All files created by lama are stored here_
* /.lama/position - _stores coordinates {x,y,z}_
* /.lama/facing - _stores facing and direction {f,d}_
* /.lama/fuel - _stores the last fuel level_

### Exposed Functions
* lama.overwrite( [_table_ t] ) - _overwrites _G.turtle, or the table provided_
* lama.getPosition() - _returns the current position in (x, y, z, facing)_
* lama.setPosition( _number_ x, _number_ y, _number_ z[, _string_ facing] ) - _sets the current position_
* lama.turnRight() - _turtle.turnRight, with tracking_
* lama.turnLeft() - _turtle.turnLeft, with tracking_
* lama.forward() - _turtle.forward, but with tracking_
* lama.back() - _turtle.back, but with tracking_
* lama.down() - _turtle.down, but with tracking_
* lama.up() - _turtle.up, but with tracking_
* lama.refuel( [_number_ amount] ) - _turtle.refuel, but with tracking_

### Internal Tables
* fuel - _stores fuel level and saving/loading functions for fuel level_
* facing - _stores the current facing (north/south/east/west) and the direction (facing/up/down), and saving/loading functions for those values_
* position - _stores x, y, z position, and the save/load functions for those values.  Also includes update function_
* env - _the environment (anything set in it is available at lama.name)_

### Internal Functions
* facing.load - _if previous data is available, it'll load it, otherwise it'll try GPS then default to north_
* facing.save - _saves facing_
* facing.turnRight - _changes the internal facing value clockwise on a compass (ei north -> east)_
* position.load - _if previous data is available, it'll load it, otherwise it'll try GPS then default to {1,1,1}_
* position.save - _saves position_
* position.update - _updates the position based on current direction and difference in fuel level_
* fuel.load - _loads fuel data or defaults to current fuel level_
* fuel.save - _saves fuel data_