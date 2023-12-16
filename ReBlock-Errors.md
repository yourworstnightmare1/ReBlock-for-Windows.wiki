# Windows Errors for ReBlock and all tools (excluding Updater)
These are the documented known error codes for **ReBlock for Windows**, **appUnblocker**, **RBootstrapper**, and **RBCommandLineTool (indev)**.

| Error Code | Reason | Solution |
| - | - | - |
| Win_RB_01_FILE_NOT_FOUND | ReBlock attempted to open a file that doesn't exist. | Check if the file exists or is corrupt. You may have to reinstall ReBlock. |
| Win_RB_02_NETWORK_ERROR | ReBlock attempted to open a link through your default browser and failed. | Check that your antivirus or Windows Firewall isn't stopping Command Prompt, or check your network connection. |
| [Windows] Nonexistent command | ReBlock attempted to execute a batchscript command that doesn't exist within `System32`. | This is an error on our part. You could attempt to fix it by modifying the source code or wait for a fix. |
| Win_appUnb_01_ELEVATION_FAILED | appUnblocker failed to set the elevation of the requested app. | You may be running ReBlock on an unsupported device. See [Compatability](https://github.com/yourworstnightmare1/ReBlock-for-Windows/wiki/Compatability#windows) for more info.
| Win_appUnb_02_FAILED_TO_OPEN_APP | appUnblocker failed to open the requested app. | The app may not exist or is corrupted. Try reinstalling the app. |
| Win_appUnb_03_FILE_NOT_FOUND | appUnblocker attempted to open a file that doesn't exist. | Check if the file exists or is corrupt. |
| Win_Bootstrapper_01_EXECUTION_FAILED | ReBlock's tool bootstrapper failed to open the requested tool that it tried to open. | Attempt to reinstall ReBlock. |
| Win_Bootstrapper_02_ELEVATION_FAILED | ReBlock's tool bootstrapper failed to elevate the rights of the requested tool. It opens with default user permissions. | You may be running ReBlock on an unsupported device. See [Compatability](https://github.com/yourworstnightmare1/ReBlock-for-Windows/wiki/Compatability#windows) for more info.
| Win_RBCMDTool_01_COMMAND_NOT_FOUND | The command that was input doesn't exist. The app closes without notice. | Check that the command exists. Use the `help` command to do this. |