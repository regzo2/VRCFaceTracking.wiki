# Advanced Parameter Setup
This section will go over the various parameter types, which ones are appropriate to use, and how to set them up in Animator Controllers in order to use them for VRCFaceTracking.

## Parameters in General
VRCFaceTracking provides the user with many parameters that can be used to control animations on a VRChat Avatar, using Animation Controllers. You can find all the available parameters [here](https://github.com/benaclejames/VRCFaceTracking/wiki/Parameters). Each parameter has a Range that they can return a value in. 

* All Combined Lip parameters return a value between -1 and 1 for example (0 to 1 returns one thing, 0 to -1 returns another).

**All** parameters come in various forms: **Float**, **Binary**, and **Bool**. Each of them have their own advantages and drawbacks, so picking which parameters will be using what type will be important to getting the best face tracking performance and space-savings.

It's also important to use Combined parameters as much as possible, as you will be getting a huge amount of space savings by using them.

## Float Parameters
Float parameters are, for the most part, the best parameters to use: they are the most flexible, have priority*, get smoothed over the network (if under priority*), and easiest to setup parameter for face tracking animations. Float parameters have the ability to be used in Blend Trees, which gives them the ability to blend between multiple animations at a time.

*Priority is an attribute given to a Float parameter which makes it operate under IK Sync, the fastest available in VRChat. Only float parameters and only up to 8 of them can operate in this mode. 

Float parameters are typically driven with a Blend Tree, such as the one pictured below:

**Picture of 1D Blend Tree, and maybe one demonstrating a Combined Lip parameter**

There are multiple Float parameters that are given in an X and Y distinction, and using a 2D Blend Tree is the best way to control these parameters. Here is an example of how you would drive such a parameter:

**Picture of 2D Blend Tree**

## Boolean Parameters
Boolean parameters are the most space-effective form of parameters, which includes Binary Parameters and Bool Toggles.

Below is an example how they typically appear in a VRC Avatar Descriptor's Parameters:

**Picture of VRC Parameters with Binary Params**

### Binary Parameters
Binary parameters are a set of parameters which take advantage of the binary counting system in order to save space inside of the VRC Avatar Descriptor's Parameters. All binary parameters are able to be smoothed using animation transitions, and *All* parameters are binary parameter-applicable, so if you are looking to compact your face tracking setup, Binary Parameters are a good solution for that purpose.

**You can use the [Binary Parameter Tool](https://github.com/regzo2/BinaryParameterTool/releases), a Unity Editor plugin, to drive an existing Float Parameter inside of an Animator using its Binary version, or create animations dedicated to the Binary parameter.**

### Bool Toggles
Bool Toggles are simply a parameter that can be toggled on or off. *All* float parameters are able to be set as a bool toggle parameter.

Most Bool toggles activate whenever the Float value of a parameter returns greater that 0.5. Exceptions are given on the [Parameters](https://github.com/benaclejames/VRCFaceTracking/wiki/Parameters#custom-binaries) wiki page.