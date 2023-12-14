# FAQ

### [`Windows`] Q: Command Prompt is blocked by my system administrator/organization. What do I do?
A: Here's how to fix this problem:

1. Open Run by using Win + R and typing in `gpedit.msc` (opens local Group Policy Editor). This can also be done using Search and selecting Group Policy Editor.

2. Go to the `User Configuration` menu. Click `Administrative Templates` and select `System`.

3. Go to the `Prevent Access to the Command Prompt` option under the `Settings` column on the right side of the window. Double-click it.

4. Click the `Disabled` and click Agree.

This allows Command Prompt to be opened.

### [`Windows`] Q: An app still asks for administrator permissions after opening with appUnblocker.
A: This app can't be opened using appUnblocker as it calls for other services to be requested as the app/setup may need it to open.

### [`macOS`] Q: Will macOS ever get an actual ReBlock app and not a Shortcuts-based GUI?
A: I am uncertain of this. The macOS GUI was made using Shortcuts because it is quick and easy. It is also tightly integrated with macOS and is very easy to use and program, especially with all the options you get. Shortcuts are very easy to automate and can easily be run, and take up almost no storage, and can be shared securely and easily through Apple's integrations. It may have a possibility, though.
