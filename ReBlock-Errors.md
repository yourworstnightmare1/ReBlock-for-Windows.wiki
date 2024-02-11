# Known errors

This is the list of all known errors on Windows as of [v2.0](https://github.com/yourworstnightmare1/ReBlock-for-Windows/releases).
If you need to know the application IDs for ReBlock applications, view the [Developer](https://github.com/yourworstnightmare1/ReBlock-for-Windows/wiki/Developer) section of the wiki.
***

| Error code | Info | Cause | Solution |
| - | - | - | - |
| `0x01_INTEGRITY_CHECK_FAILED_01` | Could not find the file "2.0 (folder)." The file may be missing or corrupted. Please reinstall ReBlock. | The "`2.0`" folder couldn't be found. The file was called during the initial integrity check. | Reinstall ReBlock.
| `0x01_INTEGRITY_CHECK_FAILED_02` | Could not find the file "appdata (folder)." The file may be missing or corrupted. Please reinstall ReBlock. | The "`appdata`" folder couldn't be found. The file was called during the initial integrity check. | Reinstall ReBlock.
| `0x01_INTEGRITY_CHECK_FAILED_03` | Could not find the file "tools (folder)." The file may be missing or corrupted. Please reinstall ReBlock. | The "`tools`" folder couldn't be found. The file was called during the initial integrity check. | Reinstall ReBlock.
| `0x01_INTEGRITY_CHECK_FAILED_04` | Could not find the file "appunblocker (folder)." The file may be missing or corrupted. Please reinstall ReBlock. | The "`appunblocker`" folder couldn't be found. The file was called during the initial integrity check. | Reinstall ReBlock.
| `0x02_INTEGRITY_CHECK_FAILED_01` | Could not find the file "appunblocker (folder)." The file may be missing or corrupted. Please reinstall ReBlock. | The "`appunblocker`" folder couldn't be found. The file was called during the initial integrity check. | Reinstall ReBlock or install appUnblocker for ReBlock CLI by going to Branches > `appunblocker`.
| `0x01_FILE_NOT_FOUND_01` | Could not find the file "index.bat" located in "\2.0\appdata\tools\appunblocker\index.bat." The file may be missing or corrupted. Please reinstall ReBlock. | The "`index.bat`" file needed to start appUnblocker couldn't be found. The file probably got corrupted. | Reinstall ReBlock or install appUnblocker for ReBlock CLI by going to Branches > `appunblocker`.
| `0x02_FILE_NOT_FOUND_01` | Could not find the file "script.bat" located in "\main\script.bat". The file may be missing or corrupted. Please reinstall ReBlock. | The "`script.bat`" file needed to run the `StartInvokerScript` service couldn't be found. The file probably got corrupted. | Reinstall ReBlock or install appUnblocker for ReBlock CLI by going to Branches > `appunblocker`.
