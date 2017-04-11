Create a file named push.ini in same directory as executable and save it as unicode (UTF-16LE). Here are some settings:

## D3D
### Frame Limit
Sets frame rate limit to a hard coded 80 fps. Will add functionality to change later. <br>
Usage: Global <br>
Type: BOOLEAN <br>
Values: True, False

`[Settings]`<br>
`FrameLimit=True`

### Vsync
Allows user to override vysnc settings.
<br> Usage: Per-Game
<br> Type: PUSH_VSYNC_OVERRIDE_MODE
<br> Values: FORCE_ON, FORCE_OFF

`[Games]` <br>
`C:\Steam\steamapps\common\SomeGame\SomeGame.exe=1` <br>
`C:\Steam\steamapps\common\AnotherGame\AnotherGame.exe=2` <br>
`[Game Settings]` <br>
`(1).ForceVsync=FORCE_ON` <br>
`(2).ForceVsync=FORCE_OFF` <br>

## GPU
### Force maximum gpu clocks
Forces the graphics to NOT drop/lower it's gpu/memory clock speeds. Can also be accessed through in-game menu, _GPU=>Force Max Clocks_ but is not persistent.<br>
Space: Per-Game <br>
Type: BOOLEAN <br>
Values: True, False

`[Games]` <br>
`C:\Steam\steamapps\common\SomeGame\SomeGame.exe=1` <br>
`C:\Steam\steamapps\common\AnotherGame\AnotherGame.exe=2` <br>
`[Game Settings]` <br>
`(1).ForceMaxClocks=True` <br>
`(2).ForceMaxClocks=False` <br>

### D3DKMT GPU load monitoring
AMD ADL GPU load monitoring is sometimes finicky. Try D3DKMT instead.

`[Settings]`<br>
`GpuUsageD3DKMT=True`

### Overlay Interface
Set which interface Push uses.
<br> Values: PURE, RTSS

`[Settings]`<br>
`OverlayInterface=PURE`

### Keep Fps
By default the frame rate counter disappears after frame rate is stable, and returns when unstable. This setting forces frame rate counter to stay on-screen regardless of frame stability.
<br> Usage: Global <br>
Type: BOOLEAN <br>
Values: True, False

`[Settings]`<br>
`KeepFps=True`

### KeyboardHookType
Set the type of keyboard hook to use.
<br> Values: AUTO, SUBCLASS, MESSAGE, KEYBOARD, DETOURS, RAW