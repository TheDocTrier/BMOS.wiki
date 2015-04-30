Below we have an example of some code in order to create a simple gui. 

```lua
--Gui Example

local gui = dofile("lib/os/gui.lua")

local screen = gui.createSet()
local a = screen:add(2, 2, 4, 3) --Intiating new objects. 
local b = screen:add(8, 2, 4, 3)
local c = screen:add(14, 2, 4, 3)

screen:setText(a, "Aa", 2, 2) --Adding text to them. 
screen:setText(b, "Bb", 2, 2)
screen:setText(c, "Cc", 2, 2)

screen:set(a, nil, nil, colors.red) --CHanging their colors. 
screen:set(b, nil, nil, colors.blue)
screen:set(c, nil, nil, colors.yellow)

while true do --Start main loop. 
	screen:draw()
	local event = {os.pullEvent()}
	if event[1] == "timer" then
		screen:checkTime(event)
	elseif event[1] == "char" then
		term.setCursorPos(1, 5)
		break
	elseif event[1] == "mouse_click" then
		screen:checkSet(event)
	end
end
```

Here is the result. 

![Interface](https://static.dyp.im/EuVWkxKtCN/4dd6802462dd5b7f4b6ba9d87e4852a5.png)

![Button Clicked](https://static.dyp.im/qXRGTXC19a/6a4fda90fb76f4aa6a487359bb0f20fb.png)