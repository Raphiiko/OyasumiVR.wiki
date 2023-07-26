In order to get Oyasumi working with GoGo Loco, you might temporarily have to take some additional step(s): 

- [When using VRCFury's installation prefab for GoGo Loco](https://github.com/Raphiiko/OyasumiVR/wiki/Workarounds-for-GoGo-Loco)

# When using VRCFury's installation prefab for GoGo Loco

If you use VRCFury to install GoGo Loco onto your avatar, you'll find that Oyasumi is currently not able to control your animations. This is currently being fixed in VRCFury. Before this happens you have two options to fix this yourself:

### Option A (Easy): Use Oyasumi's VRCFury installation prefabs for GoGo Loco 

This is the easiest method. Grab our custom installation prefabs that include a temporary fix. You can find them [here](https://github.com/Raphiiko/OyasumiVR/raw/develop/unity/GoGoLoco%20VRCFury%20Installation%20Prefabs%20(Oyasumi%20Fix).unitypackage).

You use them exactly like you would use the default installation prefabs that come with VRCFury. 

### Option B (Medium): Modify your existing GoGo Loco installation prefabs that you already have.
<table>

<tr>
<td>

Unpack the GoGoLoco installer prefab on your avatar by right clicking it and choosing `Unpack Prefab Completely`.

</td>
<td>
<img src="https://github.com/Raphiiko/OyasumiVR/assets/111654848/99c95a7a-e8f9-4e53-b341-a0cc5d14732e" width="500" />
</td>
</tr>

<tr>
<td>

Next, with the installation game prefab (that is now unpacked) selected:

1. Scroll down to the VRCFury component
2. Under `Global Parameters`, add a new parameter
3. Name it `VRCEmote`

</td>
<td>
<img src="https://github.com/Raphiiko/OyasumiVR/assets/111654848/c8b3f8fd-4585-453c-ae77-96f395ddda5f" width="500" />
</td>
</tr>

<tr>
<td>

You're done, you can upload your avatar now!

</td>
<td>
</td>
</tr>
</table>

