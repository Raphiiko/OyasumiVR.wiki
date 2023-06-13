In order to get Oyasumi working with GoGo Loco, you might temporarily have to take some additional steps: 

- [When using VRCFury's installation prefab for GoGo Loco](https://github.com/Raphiiko/Oyasumi/wiki/Workaround-for-sleeping-animations-with-GoGoLoco-1.7.6-and-up#when-using-vrcfurys-installation-prefab-for-gogo-loco)
- ~~[Fixing GoGo Loco's sleep mode](https://github.com/Raphiiko/Oyasumi/wiki/Workaround-for-sleeping-animations-with-GoGoLoco-1.7.6-and-up#fixing-gogo-locos-sleep-mode)~~ **No longer necessary as of GoGo Loco 1.7.9!**

# When using VRCFury's installation prefab for GoGo Loco

If you use VRCFury to install GoGo Loco onto your avatar, you'll find that Oyasumi is currently not able to control your animations. This is currently being fixed in VRCFury. Before this happens you have two options to fix this yourself:

### Option A (Easy): Use Oyasumi's VRCFury installation prefabs for GoGo Loco 

This is the easiest method. Grab our custom installation prefabs that include a temporary fix. You can find them [here](https://github.com/Raphiiko/Oyasumi/raw/develop/unity/GoGoLoco%20VRCFury%20Installation%20Prefabs%20(Oyasumi%20Fix).unitypackage).

You use them exactly like you would use the default installation prefabs that come with VRCFury. 

### Option B (Medium): Modify your existing GoGo Loco installation prefabs that you already have.
<table>

<tr>
<td>

Unpack the GoGoLoco installer prefab on your avatar by right clicking it and choosing `Unpack Prefab Completely`.

</td>
<td>
<img src="https://github.com/Raphiiko/Oyasumi/assets/111654848/99c95a7a-e8f9-4e53-b341-a0cc5d14732e" width="500" />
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
<img src="https://github.com/Raphiiko/Oyasumi/assets/111654848/c8b3f8fd-4585-453c-ae77-96f395ddda5f" width="500" />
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

# Fixing GoGo Loco's sleep mode (NO LONGER NECESSARY FOR GoGo Loco 1.7.9+)

This issue has been fixed in 1.7.9. If you're on GoGo Loco 1.7.6 - 1.7.8, either upgrade to 1.7.9, or follow these instructions:

Currently, the sleep mode in GoGo Loco 1.7.6+ is broken. This will be fixed in GoGo Loco 1.7.9, but until that releases, the following workaround is required. 

Here's how you can fix it:

<table>

<tr>
<td>

First, figure out which base controller you are using:
<br>

1. If you've installed GoGo Loco using VRCFury, you're looking for `Assets/GoGo/GoLoco/GoControllersWD/GoLocoBaseWD.controller`.

2. If you've installed GoGo Loco manually, it's either going to be `Assets/GoGo/GoLoco/GoControllersWD/GoLocoBaseWD.controller` or `Assets/GoGo/GoLoco/GoControllers/GoLocoBase.controller`.

If you are still not sure which controller you are using, you can modify both.

</td>
<td>
<img src="https://github.com/Raphiiko/Oyasumi/assets/111654848/113440cb-1463-4af5-a968-f22a86aafcb1" width="500" />
</td>
</tr>

<tr>
<td>

Now open your controller, and go into the `Poses` layer. From there, go into `Posing > Wait For An Action`:

</td>
<td>
<img src="https://github.com/Raphiiko/Oyasumi/assets/111654848/9b1ffe84-e77e-445d-bd1d-db2e2915b2e9" width="500" />
</td>
</tr>

<tr>
<td>

Now select the transitions between `Local` and `(Up) Posing`. In your inspector, select the third transition from the top, and then add a new condition near the bottom.

</td>
<td>
<img src="https://github.com/Raphiiko/Oyasumi/assets/111654848/c8b4378d-442d-409f-a204-eb176da29f75" width="500" />
</td>
</tr>

<tr>
<td>

For this new condition, set the parameter to `VRCEmote`, the operator to `NotEqual`, and the value to `214`.

</td>
<td>
<img src="https://github.com/Raphiiko/Oyasumi/assets/111654848/9bb9c9d0-65fd-4b91-b0c2-12667c3292f9" width="500" />
</td>
</tr>

<tr>
<td>

Now select the transitions between `InStation Crouch` and `(Up) Posing)`. (1)

Here you have to do the same what you just did, for these two transitions:

2. Select the first transition
3. Add a new condition
4. Set it to `VRCEmote`, `NotEqual`, `214`.
5. Select the second transition
6. Add a new condition
7. Set it to `VRCEmote`, `NotEqual`, `214`.

</td>
<td>
<img src="https://github.com/Raphiiko/Oyasumi/assets/111654848/c11b2738-b915-40dc-bab0-9064de1ec8f2" width="500" />
<img src="https://github.com/Raphiiko/Oyasumi/assets/111654848/c898dae2-71f6-4ad2-819b-65e455d0c436" width="500" />
<img src="https://github.com/Raphiiko/Oyasumi/assets/111654848/b7914fee-ccf1-4b23-9bfc-3c44a264dc6f" width="500" />
<img src="https://github.com/Raphiiko/Oyasumi/assets/111654848/ff89633a-0b8f-4cfb-95c6-a31622eeb11e" width="500" />
<img src="https://github.com/Raphiiko/Oyasumi/assets/111654848/27154e65-3f6a-4de2-95e4-b766bc31d4f6" width="500" />

</td>
</tr>

<tr>
<td>

You're done modifying GoGo Loco!

</td>
<td>
</td>
</tr>

</table>


