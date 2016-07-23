Initial SimpleShow idea and development roadmap.

Goal:  Create a general purpose KODI Add-on which can be used to trigger show effects (lights, etc.) synchronized with video (or audio?) playback.

When play is started (Player.onPlayBackStarted()) SimpleShow will check for a file of same name as playing file with a different extension for SimpleShow (.ssxml ?).  The (XML?) file will be loaded which will contain a list of time stamps with urls to issue.

SimpleShow will need to monitor for stop, pause, speed change, seeking, etc.

Perhaps future versions could support:
Start, stop, etc. issued commands.
A default file.  