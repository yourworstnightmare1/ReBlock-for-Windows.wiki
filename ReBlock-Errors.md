## macOS Errors

| Error Code | Error Info | Error Type | Solution | Versions applicable in |
| --- | ---------- | --- | --- | --- |
| RB01_DEVICE_MODEL_NOT_COMPAT | Your device is not supported by ReBlock. Please use this on a Mac. | System | Use ReBlock on a macOS device. | v1.0, v2.0 |
| RB02_DEVICE_MODEL_NOT_COMPAT | Your device is not supported by ReBlock: watchOS does not have enough system resources to use ReBlock. | System | Use ReBlock on a macOS device. | v1.0, v2.0 (_Listed under RB01_DEVICE_MODEL_NOT_COMPAT_) |
| RB02_SILICON_X86_NOT_SUPPORTED | Your device is using a Mac version below the minimum that Apple silicon supports (macOS 11+ (Big Sur)). You can still use ReBlock but it may not work as intended. | System | Use ReBlock on a Mac device with macOS 12+. | v1.0, v2.0 |
| RB03_NETWORK_UNAVAILABLE | You are not connected to the Internet. Please check your connection. You can still use ReBlock, but some features may not work as intended. | Networking | Connect to the Internet. | v1.0, v2.0 |
| RB04_ITEM_UNAVAILABLE | ReBlock failed to find the item "{itemname}"! Please make sure it is installed or hasn't had its name changed. | App /User | Ensure that the item that ReBlock is trying to install can be found. | v2.0 |

### AppUnblocker Errors | macOS

| Error Code | Error Info | Error Type | Solution | Version applicable in |
| --- | --- | --- | --- | --- |
| appunb01 | Failed to execute selected app! Please check that the file is a .app or exists. | App/System | Check that the app exists or is a .app file. | v2.0 |
| appunb02 | Failed to find script "{scriptname}"! Please reinstall the ReBlock libitems directory or check that they exist! | App/System | Reinstall the libitems zip folder and place it into the ~/yourusername/Library folder. | v2.0