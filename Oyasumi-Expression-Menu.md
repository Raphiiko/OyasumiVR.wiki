**Note: The expression menu is no longer officially being supported. While OSC control will remain, the built-in SteamVR overlay will be the recommended way for running these actions from VR going forward.**

Some Oyasumi features can be controlled over OSC. Because of this, it is possible to control these features from the expression menu on your avatar.
A premade asset was made that you can use to add this functionality to your avatar. This page will go over how to install this on your avatar.

For more information on how exactly these features are controlled over OSC, please check out the page on ["Controlling Oyasumi over OSC"](https://github.com/Raphiiko/Oyasumi/wiki/Controlling-Oyasumi-over-OSC).

## Preview
<table>
<tr>
<td><b>English</b></td>
<td></td>
<td></td>
</tr>
<tr>
<td>
<img width="300" src="https://user-images.githubusercontent.com/111654848/208749809-a6918880-7709-41de-86e1-fe9a3b54b1ea.png">
</td>
<td>
<img width="300" src="https://user-images.githubusercontent.com/111654848/198637538-4bf999af-a85a-4d99-8eff-5f0f1270305e.png">
</td>
<td>
<img width="300" src="https://user-images.githubusercontent.com/111654848/208749880-77eee988-abf4-4cd9-bb78-a5f9678ded46.png">
</td>
</tr>
<tr>
<td><b>日本語</b></td>
<td></td>
<td></td>
</tr>
<tr>
<td>
<img width="300" src="https://user-images.githubusercontent.com/111654848/208750478-17a3481d-12ce-4e2d-9244-e03af6ad7364.png">
</td>
<td>
<img width="300" src="https://user-images.githubusercontent.com/111654848/198637596-dcc93aef-04d8-4828-811f-8d6385abd898.png">
</td>
<td>
<img width="300" src="https://user-images.githubusercontent.com/111654848/208752154-9ea2de61-155c-4cc5-8994-cd0443c3c7b7.png">
</td>
</tr>
</table>

## Installation Guide


### 1. Import VRCFury into your project.

1. Download the latest version of [VRCFury](https://gitlab.com/VRCFury/VRCFury/-/releases).

2. Import the package, by dragging it into Unity.

### 2. Import the package

1. Download the latest [Unity Package](https://github.com/Raphiiko/Oyasumi/blob/develop/unity/OyasumiExpressionMenu_v1.1.0.unitypackage?raw=true) for the expression menu. 

2. Import the package, by dragging it into Unity.

### 3. Add the expression menu to your avatar

From your assets, in the Oyasumi/ExpressionMenu folder, drag "Oyasumi Expression Menu [EN] (VRCFury)" onto your avatar.

![Unity_CULhZwsUcT](https://user-images.githubusercontent.com/111654848/208749542-7335c799-bf91-406d-9b2f-a918ed81756e.png)

### 4. Upload your avatar

Not much more to it!

### 5. Enable OSC and reset your avatar config.

For the new parameters to become controllable over OSC, you have to enable OSC in VRChat, and reset your avatar config.
You can do this as follows:
1. Open your expression menu and choose "Options", then "OSC"
2. Enable OSC with the toggle
3. Go back to "Options", then "OSC"
4. Choose "Reset Avatar" from the same menu.

![VRChat_HM0HElmL05](https://user-images.githubusercontent.com/111654848/201162416-788db928-13fe-44b5-8f12-28a7f28b1f95.gif)

Everything should now be controllable by Oyasumi over OSC!



