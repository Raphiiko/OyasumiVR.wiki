If you're reading this, it's likely because you're running into issues with missing runtimes, specifically either the .NET Core runtime, or the ASP.NET Core runtime. OyasumiVR requires both in order to run some of its modules. Normally OyasumiVR should be able to install these runtimes for you automatically, but sometimes this might simply just not work.

Don't worry, I'm here to help! Just read along this guide on some options of what you can try. If you're still getting stuck after this, please reach out on our [Discord](https://discord.gg/7MqdPJhYxC) or [Twitter](https://twitter.com/Raphiiko)! I'll be happy to help you out. 

## Reboot your PC

First of all, if you've had OyasumiVR install the missing runtimes but OyasumiVR still doesn't see them after starting it back up: **Reboot your PC**! Although they should theoretically appear immediately after installation, they sometimes just don't become usable yet before a reboot. If anything, give this a try first!

## How to check your runtime installations

You can check which runtimes are installed with the command `dotnet --list-runtimes`. If you're not sure how to run this, follow the following steps.

1. Press `Win+R`: Windows' "run" dialog should pop up.
2. Enter `cmd` into the text field, and press OK.
3. The command prompt should pop up now.
4. Enter `dotnet --list-runtimes` into the prompt, and press enter.

The prompt should now list all the installed .NET runtimes. The list should contain the following two runtimes:

1. `Microsoft.NETCore.App 7.0.11 [C:\Some\Installation\Path]`
2. `Microsoft.AspNetCore.App 7.0.11 [C:\Some\Installation\Path]`

The versions there should match the versions that OyasumiVR asks for. As of right now this is 7.0.11, unless I've forgotten to update this page! Regardless: OyasumiVR will tell you exactly which versions it expects.

![WindowsTerminal_6qMOjGk0Sv](https://github.com/Raphiiko/OyasumiVR/assets/111654848/78f1d631-75ac-433c-9349-f4b70ba77d05)

If you do _not_ see these two in the list, it means these runtimes have not been installed properly and are not available, in which case please continue on with this guide for methods of fixing this. If they are in the list and this still occurs, please contact me on Discord/Twitter! 

## Fixing your runtime installations

If one does not work, move onto the next!

### 1. Have OyasumiVR install them automatically

If the runtimes are missing, OyasumiVR will prompt you to install them automatically. I assume you've already tried this, so like I mentioned before, give your PC a reboot after doing this if OyasumiVR does not see the newly installed runtimes yet.


### 2. Try OyasumiVR's Steam release

If you're not on OyasumiVR's Steam release, I can recommend giving it a go. Steam will try to make sure the correct runtimes are installed before OyasumiVR is launched. 

### 3. Install the required runtimes manually

#### 3a. Install the ASP.NET Hosting bundle

This installer includes both the .NET Core runtime and the ASP.NET Core runtime in one installer. This is your first best bet:

1. Navigate to Microsoft's download page for these runtimes: <https://dotnet.microsoft.com/en-us/download/dotnet/7.0>
2. Download the ASP.NET Core Runtime "Hosting Bundle" for Windows.
3. Install the bundle.
4. (Optionally) Restart your PC. You can try to start OyasumiVR first to see if the issue is already fixed, but if it's not, now is when you should try to reboot.

<table>
<tr>
<td><img src="https://github.com/Raphiiko/OyasumiVR/assets/111654848/de873119-0c29-4030-a6b4-80a41712fb7e"/></td>
</tr>
</table>

#### 3b. Install the .NET Core and ASP.NET Core runtimes individually

Sometimes installing the hosting bundle does not succeed in getting you the exact versions you need. This can be caused by other versions of the runtimes already being installed. In this case you need to install the missing runtimes individually.

1. Again, navigate to Microsoft's download page for these runtimes: <https://dotnet.microsoft.com/en-us/download/dotnet/7.0>
2. Download the "x64" .NET Runtime for Windows.
3. Install this downloaded runtime.
4. Download the "x64" ASP.NET Core Runtime for Windows.
5. Install this downloaded runtime too.
6. (Optionally) Restart your PC. You can try to start OyasumiVR first to see if the issue is already fixed, but if it's not, now is when you should try to reboot.

<table>
<tr>
<td><img src="https://github.com/Raphiiko/OyasumiVR/assets/111654848/56662437-2619-4a66-b9ea-8ea21159f24c"/></td>
<td><img src="https://github.com/Raphiiko/OyasumiVR/assets/111654848/683134f1-44b6-4c77-82af-3b60a027ced3"/></td>
</tr>
</table>

### 4. Last resort: Uninstall all .NET runtime versions

By now your runtimes should be installed properly, but just in case you still have issues, there's always the nuclear option: starting from a clean slate. By that I mean removing anything .NET runtime that's (already) installed on your machine, and installing just the ones you need. This is generally not recommended, as you might be removing runtimes that are needed by other software on your machine, that would then have to be reinstalled. If you go this route, remember this for if you run into missing runtimes with other software.

1. Open "Add or Remove Programs" from your start menu.
2. Search for "net" in the list of installed software
3. Uninstall any installed version of the .NET runtimes, such as .NET Core/Framework, ASP.NET Core, .NET Hosting bundles, and so on.
4. Reboot your PC
5. Verify that no more runtimes are installed by running `dotnet --list-runtimes` in the command prompt
6. Install the required frameworks according to the steps in the section "2. Install the required runtimes manually".
7. Reboot your PC

The runtimes should now be available, and OyasumiVR should be able to launch!

