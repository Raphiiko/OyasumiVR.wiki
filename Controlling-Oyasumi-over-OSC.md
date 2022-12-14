Some Oyasumi features can be controlled over OSC. 
This page goes over the exact specification of how Oyasumi can be controlled this way.

For an easy to use, premade package that uses this through an expression menu on your avatar, please check out the page on the [Oyasumi Expression Menu](https://github.com/Raphiiko/Oyasumi/wiki/Oyasumi-Expression-Menu).

### Toggles

There are are a few toggles that can be controlled over OSC. All of them expect a single boolean value. Any OSC message that would not change the value from its current state is ignored.

<table>
<tr>
<td><b>OSC Address</b></td>
<td><b>Description</b></td>
</tr>
<tr>
<td><i>/avatar/parameters/Oyasumi/SleepMode</i></td>
<td>Sets the sleep mode to active (true) or inactive (false).</td>
</tr>
<tr>
<td><i>/avatar/parameters/Oyasumi/SleepingAnimations</i></td>
<td>Sets whether sleeping animation automations are currently enabled (true) or disabled (false).</td>
</tr>
<tr>
<td><i>/avatar/parameters/Oyasumi/StatusAutomations</i></td>
<td>Sets whether status automations are currently enabled (true) or disabled (false).</td>
</tr>
<tr>
<td><i>/avatar/parameters/Oyasumi/AutoAcceptInviteRequests</i></td>
<td>Sets whether automatically accepting invite requests is currently enabled (true) or disabled (false).</td>
</tr>
</table>

### Commands

There are several commands that can be sent to Oyasumi, using the `Oyasumi/Cmd` parameter. This parameter lives at the OSC address `/avatar/parameters/Oyasumi/Cmd`. It expects an integer value, and is meant to be used with "Button" controls in VRChat menus.
Commands are activated whenever the value at this address changes to the command's respective value. Therefore, if you want to execute the same command twice, you first have to reset the value back to `0`. 

The following commands are currently available:

<table>
<tr>
<td><b>Command Number</b></td>
<td><b>Name</b></td>
<td><b>Description</b></td>
</tr>
<tr>
<td>0</td>
<td>Idle</td>
<td>Reserved to do nothing. This is the idle value for the value at the command address. It is used to reset between activating commands.</td>
</tr>
<tr>
<td>1</td>
<td>Initialize</td>
<td>Setting this will make Oyasumi synchronize its internal state to VRChat. Currently, this means it will set the current states for the available toggles to their respective parameters.</td>
</tr>
<td>2</td>
<td>Turn off all trackers</td>
<td>Turns off all currently connected Tracker devices that are capable of being turned off.</td>
</tr>
<tr>
<td>3</td>
<td>Turn off all controllers</td>
<td>Turns off all currently connected Controller devices that are capable of being turned off.<br><i>Has a deliberate 2 second delay to give users who use this from an expression menu the time to close the menu before their controller turns off.</i></td>
</tr>
<tr>
<td>4</td>
<td>Turn off all devices</td>
<td>Turns off all currently connected devices that are capable of being turned off.<br><i>Has a deliberate 2 second delay to give users who use this from an expression menu the time to close the menu before their controller turns off.</i></td>
</tr>
</table>
