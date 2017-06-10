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


| Name             | Usage    | Category | Type                     | Default | Values                                          | Description                                                                                                                                                                                 | In-game Node          |
|------------------|----------|----------|--------------------------|---------|-------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------|
| ForceMaxClocks   | Per-Game | GPU      | Boolean                  | FALSE   | True, False                                     | Forces the graphics to NOT drop/lower it's gpu/memory clock speeds.                                                                                                                         | GPU=>Force Max Clocks |
| ForceVsync       | Per-Game | D3D      | PUSH_VSYNC_OVERRIDE_MODE |         | FORCE_ON, FORCE_OFF                             | Allows user to override vysnc settings.                                                                                                                                                     |                       |
| FrameLimit       | Global   | D3D      | Boolean                  | FALSE   | True, False                                     | Sets frame rate limit to a hard coded 80 fps. Will add functionality to change later.                                                                                                       |                       |
| GpuUsageD3DKMT   | Global   | GPU      | Boolean                  | FALSE   | True, False                                     | AMD ADL GPU load monitoring is sometimes finicky. Try D3DKMT instead.                                                                                                                       |                       |
| KeyboardHookType | Global   | General  |                          |         | AUTO, SUBCLASS, MESSAGE, KEYBOARD, DETOURS, RAW | Set the type of keyboard hook to use.                                                                                                                                                       |                       |
| KeepFps          | Global   | General  | Boolean                  | FALSE   | True, False                                     | By default the frame rate counter disappears after frame rate is stable, and returns when unstable. This setting forces frame rate counter to stay on-screen regardless of frame stability. |                       |
| OverlayInterface | Global   | General  |                          | PURE    | PURE, RTSS                                      | Set which overlay interface Push uses.                                                                                                                                                      |                       |