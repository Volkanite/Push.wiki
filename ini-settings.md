Create a file named push.ini in same directory as executable and save it as unicode (UTF-16LE). See https://github.com/Volkanite/Push/blob/master/resources/ini.txt

Here are some examples:

## Examples
### Global

`[Settings]`<br>
`FrameLimit=True`

### Per-Game

`[Games]` <br>
`C:\Steam\steamapps\common\SomeGame\SomeGame.exe=1` <br>
`C:\Steam\steamapps\common\AnotherGame\AnotherGame.exe=2` <br>
`[Game Settings]` <br>
`(1).ForceVsync=FORCE_ON` <br>
`(2).ForceVsync=FORCE_OFF` <br>