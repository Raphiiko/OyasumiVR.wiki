Some Oyasumi features can be controlled over OSC. Because of this, it is possible to control these features from the expression menu on your avatar.
A premade asset was made that you can use to add this functionality to your avatar. This page will go over how to install this on your avatar.

For more information on how exactly these features are controlled over OSC, please check out the page on ["Controlling Oyasumi over OSC"](https://github.com/Raphiiko/Oyasumi/wiki/Controlling-Oyasumi-over-OSC).

## Preview
<table>
<tr>
<td><b>English</b></td>
<td></td>
<td><b>日本語</b></td>
<td></td>
</tr>
<tr>
</tr>
<td>
<img src="https://user-images.githubusercontent.com/111654848/198637468-2c9ac094-c5ec-45c5-89e8-4c6646103994.png">
</td>
<td>
<img src="https://user-images.githubusercontent.com/111654848/198637538-4bf999af-a85a-4d99-8eff-5f0f1270305e.png">
</td>
<td>
<img src="https://user-images.githubusercontent.com/111654848/198637570-d71a2bc9-940a-4546-8e5f-084199dc132b.png">
</td>
<td>
<img src="https://user-images.githubusercontent.com/111654848/198637596-dcc93aef-04d8-4828-811f-8d6385abd898.png">
</td>
</table>

## Installation Guide

### 1. Import the package

1. First of all, download the latest [Unity Package](https://github.com/Raphiiko/Oyasumi/blob/develop/unity/OyasumiExpressionMenu_v1.0.0.unitypackage?raw=true) for the expression menu. 

2. Import the package, by dragging it into Unity.<br>
  ![image](https://user-images.githubusercontent.com/111654848/198646339-d6fedcf2-a9c3-4d82-a5d3-ba992872bb4a.png)

### 2. Setting Menu Parameters

You have to add the required menu parameters to your avatar. How to do this depends on if you already have menu parameters set for your avatar.

#### a. No existing menu parameters

If your avatar does not have any existing menu parameters, you can simply drag the `OyasumiParameters` right into the Parameters slot on your VRC Avatar Descriptor.

![chrome_rCxTkTpss4](https://user-images.githubusercontent.com/111654848/198650916-809c1b31-56db-436f-9d61-c6c6496958fe.png)

#### b. Merge parameters with VRCAvatar3Tools

If your avatar already has menu parameters, you need to add Oyasumi's parameters to them. The easiest way to do this is with AvatarTools3.

You can do this as follows:

1. [Download VRCAvatar3Tools](https://booth.pm/ja/items/2207020) and import the Unity package like you did for Oyasumi's expression menu.

2. From the menu bar, choose VRCAvatars3Tools -> ExpressionParametersCombiner<br>
![image](https://user-images.githubusercontent.com/111654848/198653056-d872248a-eff4-4bb7-b9ea-14e30062af05.png)

3. In the "Src ExpressionParameters" put the `OyasumiParameters` object, In "Dst ExpressionParameters" put your existing menu parameters object, then click "Combine".<br>
![image](https://user-images.githubusercontent.com/111654848/198653768-fc149ce1-3cc1-4456-95ae-0661f271e36e.png)

#### c. Add the parameters by hand

Alternatively, if you already have menu parameters on your avatar, you can add Oyasumi's required parameters manually.

Open your existing menu parameters, and add the parameters from `OyasumiParameters` to the end of your existing list.
They should look something as follows:
![image](https://user-images.githubusercontent.com/111654848/198656311-23b73371-c348-44a9-9687-13b009d71e34.png)


### 3. Adding the menu

Like with the menu parameters, how to add the menu to your avatar depends on if your avatar already has an expression menu for it set up.

#### a. No existing expression menu
If your avatar does not have any existing expression menu, you can simply drag the desired menu right into the Menu slot on your VRC Avatar Descriptor. 

There is one menu included for each language. Assuming you want the English menu, use `OyasumiMenuEN`.

![chrome_7gBddiKFgv](https://user-images.githubusercontent.com/111654848/198660118-89ac9d04-b9db-44d3-a383-1b107e612eca.png)

#### b. Add a submenu to your existing expression menu
If your avatar already has an expression menu, you probably want to add Oyasumi's expression menu as a submenu. You do this as follows

1. Open your existing menu and add a new control<br>
![image](https://user-images.githubusercontent.com/111654848/198661514-0a303506-efb3-4718-b00c-e18243c0c6bd.png)

2. Configure the control as a submenu<br>
For "Name", we'll pick "Oyasumi", but you can set anything you want here.<br>
For "Type", select "Sub Menu".<br>
For "Sub Menu", put in the Oyasumi menu for the language you want to use. Assuming you want the English menu, use `OyasumiMenuEN`.<br>
For "Icon", you can optionally set the Oyasumi icon. You'll find it under `Oyasumi/ExpressionMenu/Icons/OyasumiIconLogo`.<br>
![image](https://user-images.githubusercontent.com/111654848/198662460-2f773a8d-1fe9-4bb1-9159-5f406a127c04.png)

### 4. Enable OSC and reset your avatar config.

For the new parameters to become controllable over OSC, you have to enable OSC in VRChat, and reset your avatar config.
You can do this as follows:
1. Open your expression menu and choose "Options", then "OSC"
2. Enable OSC with the toggle
3. Choose "Reset Avatar" from the same menu.

![VRChat_HM0HElmL05](https://user-images.githubusercontent.com/111654848/201162416-788db928-13fe-44b5-8f12-28a7f28b1f95.gif)

Everything should now be controllable by Oyasumi over OSC!



