### Welcome to the real-snow-mesh wiki!

Well, why?
I really like the simplicity of the original Real Snow addon, but it is no longer being updated / maintained.

So, what broke?
My understanding is that the methods and names of shader node sockets changed in a way to align with industry standards.  That is good for Blender - they should, to the extent possible, align with industry standards.  The connecting sockets changed from index based to name based.  The first revision of this addon seeks only to get it  working, so for example,

    principled.distribution = "MULTI_GGX"
    principled.subsurface_method = "RANDOM_WALK_SKIN"
    principled.inputs[0].default_value[0] = 0.904   # Base color
    principled.inputs[0].default_value[1] = 0.904
    principled.inputs[0].default_value[2] = 0.904
    principled.inputs[7].default_value = 1          # Subsurface weight
    principled.inputs[9].default_value = 1          # Subsurface scale
    principled.inputs[8].default_value[0] = 0.36    # Subsurface radius
    principled.inputs[8].default_value[1] = 0.46
    principled.inputs[8].default_value[2] = 0.6
    principled.inputs[12].default_value = 0.224     # Specular
    principled.inputs[2].default_value = 0.1        # Roughness
    principled.inputs[19].default_value = 0.1       # Coat roughness
    principled.inputs[20].default_value = 1.2       # Coat IOR

became

    principled.distribution = "MULTI_GGX"
    principled.subsurface_method = "RANDOM_WALK_SKIN"
    principled.inputs["Base Color"].default_value = (0.904, 0.904, 0.904, 1.0)
    principled.inputs["Subsurface IOR"].default_value = 1.0
    principled.inputs["Subsurface Radius"].default_value = (0.36, 0.46, 0.6)
    principled.inputs["Specular IOR Level"].default_value = 0.224
    principled.inputs["Roughness"].default_value = 0.1
    principled.inputs["Coat Roughness"].default_value = 0.1
    principled.inputs["Coat IOR"].default_value = 1.2


I haven't the will or wherewithal to keep up to date with industry standards, and there is no reason to expect that this won't happen again.  What I noticed though is when I manually installed the original addon in Blender 4.3, There were many errors, and I was left with a material that had all of the required nodes, but none of the connections.  I also noticed that if I used the addon in 4.2.3 LTS, and saved the blend file, I could append the material to either 4.3 or 4.4 and use it without any issues.  There was nothing at all wrong with the shader, just the code that connected the nodes no longer worked.

So, the next order of business is to get out of the shader creation business altogether, perhaps shipping the addon with a blend file that contains the shader and appending it to the current blend file, or simply no material at all.

If I use the included blend file approach, I would add the material with a fake user to allow for testing different snow material the user already has.  I had also thought about including the shader as an asset, but then took a look at my own asset libraries & decided to avoid this approach.  I think it would add undo complexity.  If the user didn't like the default snow, they could open the packaged blend file & change it, or make several versions and store them in one of their asset libraries.

As noted in this post on Blender Artists - [Real Snow Mesh - Mac & Win testers Please](https://blenderartists.org/t/real-snow-mesh-mac-win-testers-please/1600410) - I have no way to test on Mac or Windows.
