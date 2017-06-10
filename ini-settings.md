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