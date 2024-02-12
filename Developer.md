# Application IDs

Application | Internal Name | ID
| - | - | - |
| ReBlock | `main` | `0x01w` |
| appUnblocker | `appunb` | `0x02w` |
| ReBlock Updater | `upd` | `0x03w` |
| ReStrap Bootstrapper | `bootstrapper` | `0x04w` |

## Developer IDs

Application | Internal Name | ID
| - | - | - |
| ReBlock CLI Debugger | `debug` | `1x01wd` |
| ReBlock (developer ver.) | `main_dev` | `1x02wd` |
| appUnblocker (developer ver.) | `appunb_dev` | `1x03wd` |
| ReBlock Updater (developer ver.) | `updTestBranch` | `1x04wd` |

# Services

ReBlock services are just names for when certain scripts are executed. For example, `dir %programfiles%\ReBlock\2.0`'s service name is `ShowRBProgramFiles-2.0`.
> [!NOTE]
> If the service pertains to **ReBlock**, then this service can be applied **anywhere to any ReBlock tool**, regardless of what tool is being run.

## Services - ReBlock

Scripts | Service Name | Ran From
| - | - | - |
| `dir %programfiles%\ReBlock` | ShowRBProgramFiles

## Services - appUnblocker

Script(s) | Service Name | Ran From
| - | - | - |
| `set__CompatLayer=RunAsInvoker` | ElevateApplicationService | script.bat (\appdata\appunblocker\script\script.bat

