Create a file named push.ini in same directory as executable and save it as unicode (UTF-16LE). Here are some settings:

## Frame Limit
Sets frame rate limit to a hard coded 80 fps. Will add functionality to change later. <br>
Space: Global <br>
Type: BOOLEAN <br>
Values: True, False

`[Settings]`<br>
`FrameLimit=True`

## Force maximum gpu clocks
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

## D3DKMT GPU load monitoring
AMD ADL GPU load monitoring is sometimes finicky. Try D3DKMT instead.

`[Settings]`<br>
`GpuUsageD3DKMT=True`

## Overlay Interface
Set which interface Push uses.
<br> Values: True, False

`[Settings]`<br>
`OverlayInterface=PURE`