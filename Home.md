This small program, consisting of the two components NoEdge.exe and NoEdgeShortcuts.dll can be used to filter hotkey combinations created by "intelligent" touchpad devices. See the comments to learn how it works.

Two environment variables can be set:

NoEdgeLog: Can be set to the name of a log file (nul as default). Should be set only for testing purposes.

NoEdgeTimeout: Time in milliseconds that must be between pressing the WINDOWS key and the next key event to recognize manual hotkey combinations (default 100 milliseconds). Should be set to a smaller value if too often manual hotkey input will be ignored and to a higher value if touchpad-generated hotkey combinations (WINDOWS + A, WINDOWS + TAB, WINDOWS + DOWN) will not be filtered out in too many cases. 

To build the program, use VisualStudio.

