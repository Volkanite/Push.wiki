### Injection 
Push0 (Kernel) => Notifies Push.exe => Injects overlay => Overlay checks for certain dlls => Hooks dll if it is loaded

Possible fallback solution (as it doesn't require kernel driver) is SetWindowsHookEx

### Keyboard (can only be changed at compile time)
**KEYBOARD_HOOK_MESSAGE** - uses SetWindowsHookEx(WH_GETMESSAGE). This is the default keyboard hook. If the game uses DirectInput then this hook mat not work as DirectInput creates a separate thread to process messages. Without knowing what thread DirectInput is using we can't fill the dwThreadId Parameter of SetWindowsHookEx().
<br> **KEYBOARD_HOOK_KEYBOARD** - uses SetWindowsHookEx(WH_KEYBOARD).
<br> **KEYBOARD_HOOK_DETOURS** - Hooks PeekMessageA and PeekMessageW of user32.dll using [DetourXS] (https://github.com/DominicTobias/detourxs). Hooks best but is least preferred as code hooking is error prone and also because this implementation requires another library.