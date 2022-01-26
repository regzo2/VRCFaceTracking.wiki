# Quick Avatar Setup

### _This guide requires an avatar to have the SRanipal blend shapes exactly name as described on the 'Blend Shapes Setup' page, as well as the avatar having a 'Body' mesh on the avatar's hierarchy._

_The animators provided are designed to work with the Vive Facial Tracker specific blend shapes. The animators are still usable for any purpose, though the animations will have to be adjusted to work with your avatar's specific blend shapes._

![body with shapekeys](https://i.imgur.com/qLlZHRO.png)

_Pictured: Avatar with a Body mesh that includes the SRanipal blendshapes_

In this quick setup guide, we will be using an existing Face Tracking animator setup and merging/adding it onto an existing avatar. This will give you a fairly basic and usable face/eye tracking setup out of the box that can be tweaked and enhanced to your liking.

## Part 1: Setting up the avatar in the scene

* Add your avatar to the scene as you normally would for VRChat
* In the VRCAvatarDescriptor on the avatar, disable 'Eye Look' and change 'LipSync' Mode to 'Viseme Parameter Only'. This will allow us to set up our own Eye and Face tracking toggles on avatars.

![](https://i.imgur.com/7AR4aZ3.png)

_Pictured: Where to look to disable Eye Look and change LipSync._

## Part 2: Adding Face Tracking to Avatar

* Download the Face Tracking Template .unitypackage and import it into your existing project.

**Note: This package includes AV3Manager, which will be a very useful tool to add the parameters and animations needed to add face tracking to avatars easily.**

**Note: There are two animators named 'Facetracking_FX' and 'Facetracking_Compact_FX'. The Compact version uses less parameter space at the cost of some fidelity for Face Tracking. 

**Note: for Eye tracking, you will need to add or merge Eyeball_Add to your avatar's Additive layer.**

* Before merging the 'Facetracking_FX' and 'Eyeball_Add' animation layers to the avatar, it is important to check if the animation layers will work with the avatar before merging.
* Add the 'Facetracking_FX' and/or 'Eyeball_Add' to your avatar's Animator Controller slot. This will let us test it inside of Unity to verify proper adhesion to the avatar.

![](https://i.imgur.com/AbSRpF3.png)

_Pictured: Example avatar with 'Facetracking_FX' attached to the Animator Controller slot._

* Play the Unity scene and test out the avatar by using it's Animator! This will let you know what shape keys are properly working on the avatar.

![](https://i.imgur.com/DKaTsJQ.gif)

_Pictured: Showing what testing the avatar might look like._

* If there are no issues with any of the animations, then the avatar is ready to merge the face tracking animators onto the avatar.

## Part 3: Merging the Face Tracking animators.

* Open up AV3Manager by going to VRLabs/Avatars 3.0 Manager.

![](https://i.imgur.com/MPT1NZu.png)

* Select your Avatar's VRC Avatar Descriptor.

![](https://i.imgur.com/KI3Xxit.png)

* Once selected, this menu should pop up.

![](https://i.imgur.com/tlnAr4L.png)

* For Face Tracking, expand the FX tab and merge the Facetracking_FX animator to your avatar's FX layer.

**Note: Make a copy of your FX layer to preserve it in-case any errors arise from the merging process.**

**Note: Only the parameters listed under 'X' should be used, other parameters from the Facetracking_FX animator do not need to be Synced.**


![](https://i.imgur.com/YC3Cf4e.gif)