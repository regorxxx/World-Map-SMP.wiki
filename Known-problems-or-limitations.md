## Out of memory errors
```
Error: JSplitter v3.7.6 ({86BB0E71-DE6C-4480-BFA5-673B29F223E1}: XXX)
Out of memory: 1332/1073741824 bytes
```
On some setups after loading a script or while running, specially with large libraries (> 100K tracks), it may be possible that the JS host crashes with an Out of Memory error (like the one above). Unfortunately that's a components limitation, in particular in x86 setups, since it can not have access to the required amount of RAM for processing. There are multiple possibilities.

- Country layer features are more memory intensive that other display features. Disable them.
- This package provides different memory modes at the settings menu. Try the one which works for you best.
- Use x64 foobar2000 along x64 components. Check if your preferred JS host provides a x64 version.
- Setting a higher RAM limit at the JS host. Input the highest number you can at the following setting (both SMP and JSplitter offer similar options):
<img width="736" height="542" alt="{0D9533EC-6175-4851-B10D-45AAB92250C6}" src="https://github.com/user-attachments/assets/96426e17-b2c4-4cb3-9e69-37990b602fd0" />

## Crash at startup when trying to load the script on a panel on portable installs
After loading a script into a panel, the panel may crash if foobar does not has the required [full] access to the folder where the scripts reside. This may happen in portable installations since Win 11 restrict permissions to folders outside 'Program Files' or 'Users'. Ask at foobar forums for support.

## Crash -unknown reason- at startup when trying to load the script on a panel
The error will warn about script files not being found, although they are in place. This is due to incorrect relative path handling on some systems. In such case, take a look at the ’_switchPaths.zip’, decompress it and follow its instructions. Scripts will be automatically edited to use absolute paths at script loading, thus fixing the problem. The cmd file (.bat) will have to be rerun on future playlist manager updates. Obviously this is only a workaround and a proper fix is expected on posterior SMP releases.

## Warning popup about a script being unresponsive
**This is not an script error but an SMP feature to avoid scripts blocking the entire software** (please don't report it). It's common for processor intensive tasks which require more time to finish (just press continue). Clicking 'stop the script' will crash the panel.

![Warning](https://user-images.githubusercontent.com/83307074/168666894-07541858-6a65-401d-ab41-517a3f1d69d1.PNG)

Since some operations may need more time than usual, to avoid seeing the popup, it’s recommended to change the timer at configuration **to the highest value allowed**. **NOTE: JSplitter allows to set it to 0 to disable it.**

![Figure 127: Slow script warning at advanced configuration.](https://user-images.githubusercontent.com/83307074/167659463-08ac6796-85af-4d00-8d85-8438e1d705e3.png)