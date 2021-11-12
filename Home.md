This small program, consisting of the two components _NoEdge.exe_ and _NoEdgeShortcuts.dll_ can be used to filter hotkey combinations created by "intelligent" touchpad devices. See the comments in the source files to learn how it works.

### Configuration

Two environment variables can be set:

**NoEdgeLog**: Can be set to the name of a log file (nul as default). Should be set only for testing purposes.

**NoEdgeTimeout**: Time in milliseconds that must be between pressing the WINDOWS key and the next key event to recognize manual hotkey combinations (default 100 milliseconds). Should be set to a smaller value if too often manual hotkey input will be ignored and to a higher value if touchpad-generated hotkey combinations (WINDOWS + A, WINDOWS + TAB, WINDOWS + DOWN) will not be filtered out in too many cases. 

**NoEdgePriority**: Priority of NoEdge.exe whenever executed. Should be set to one of _realtime_, _high_, _abovenormal_, _normal_, _belownormal_ and _idle_. This value is not case sensitive. The default is _normal_.

### Build Process

To build the program, use **VisualStudio**: Click on the project files and build the x64 release binaries. The binaries will be created in the sub-folder _x64\Release_.

### Installation

After the binaries _NoEdge.exe_ and _NoEdgeShortcuts.dll_ have been created, copy both binaries into any installation folder. Create a shortcut to _NoEdge.exe_ in the autostart folder.

Keep in mind: Depending on your build tools, it can be necessary to install C++ runtime binaries as well. For the downloadable binaries, the _Microsoft Visual C++ Redistributable_ package version 1.40 will be necessary (if not installed previously).

If you want to be able to manually activate or deaktivate the NoEdge hook, create additional shortcuts in your desktop folder, one shortcut to NoEdge.exe and one to the command _taskkill /f /im NoEdge.exe_. Select a meaningful icon from shell32.dll and select minimized window via the shortcut properties. To add the shortcuts to the start menu, use their context menu.

### Restrictions

Even if this hook works in many situations, it does not work if an application has its own hooks that handle the keyboard shortcuts. For example, if the task manager, regedit or the device manager have the focus, the NoEdge hook is deactivated. Fortunately, the hook works with the desktop and with many programs, for example the Explorer, Settings, Firefox, Thunderbird, the Command prompt, Edge, Notepad and OpenOffice work without problems.
