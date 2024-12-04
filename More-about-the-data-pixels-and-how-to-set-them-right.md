# The Guide

As a reminder, these are the data pixels place:

![](https://camo.githubusercontent.com/a9f887ab087905cc295892e7146a7072c8245d17c61fcd005705402ad290e857/68747470733a2f2f63646e2e6d6f6472696e74682e636f6d2f646174612f6361636865645f696d616765732f653665623436636632333636306233656237343562643033613563333237616430393934363532382e706e67)

Data pixels are the pixels that set how bright the pixel will be.
It uses 3 color channels for setting the brightness: RED, GREEN and BLUE.

One data pixel sets the brightness for the pixels right below it.
like this:

![image](https://github.com/user-attachments/assets/115d1561-12ab-4eb5-8499-2a494bf91f81)

* RED channel is used to set the brightness of the pixel right below.
* GREEN channel is used to set the brightness of the pixel below the RED one.
* BLUE channel is used to set the brightness of the pixel below the GREEN one.

## Examples for better understanding:
### Example 1:
![image](https://github.com/user-attachments/assets/2cce3dea-5f94-45af-acc6-69018ff3e4ae)

The data pixel has the values of R = 255, G = 0, B = 0.
Which means that pixel below the data pixel will have the maximum brightness of 100%

### Example 2:
![image](https://github.com/user-attachments/assets/cd495935-3c3a-4bff-a816-1f4a7627e537)

The data pixel has the values of R = 0, G = 255, B = 0.
Which means that pixel two tiles lower (the dark-green one in this example) the data pixel will have the maximum brightness of 100%

### Example 3:
![image](https://github.com/user-attachments/assets/a96d817f-32d1-489b-9407-5160b42f63c5)

The data pixel has the values of R = 255, G = 255, B = 0.
Which means that pixel below the data pixel and pixel below it will both have the maximum brightness of 100%

### Example 4:
![image](https://github.com/user-attachments/assets/0853dc82-096a-43f7-bc85-0b4daa7201f9)

The data pixel has the values of R = 255, G = 128, B = 0.
Which means that pixel below the data pixel has the brightness of 100% and the pixel below it has brightness of ~50%

### Example 5:
![image](https://github.com/user-attachments/assets/71ff6ca3-66d9-40e9-b9a4-9a0b1c51cb7f)

The data pixel has the values of R = 255, G = 128, B = 128.
Which means that pixel below the data pixel has the brightness of 100% and two pixels below will have the brightness of ~50%

### Example 6:
![image](https://github.com/user-attachments/assets/ca94f3e4-d5c8-41e5-9c71-a8d8bf9df08c)

It's just like an example #1, but with custom colors.
You need to set here the pixels you want to brighten.

In my case, it's icy-blue. That means that every pixel of that color, will be 100% bright

### Example 7:
![image](https://github.com/user-attachments/assets/96d84224-f3c5-4f0b-bdae-c0aa7669f7c6)

Now we use multiple columns.
The data pixels are setting values only for the pixels below them.
That means that blue data pixel sets the brightness of the color only in its column.
The magenta data pixel, for the color right below, and the color 3 tiles below **in the same column where the magenta data pixel is**, and etc with the rest of the data pixels.


### Final Example:

![image](https://github.com/user-attachments/assets/ecfc5abc-13e9-4f3b-9a46-d76180f1f435)

An example from a real skin.

![image](https://github.com/user-attachments/assets/211bb874-f781-4e81-83d2-067fbe73beb0)

Here's the color from one of the columns.
We can see that it is located in the last-up column, and we can see that it is located in the red region of the data pixel. That means that the red value of the data pixel above controls the brightness of that pixel.

If we remove all of the data except for that pixel:

![image](https://github.com/user-attachments/assets/d281f013-82c1-4efd-b3eb-e3a8f101a993)

We will get a result like this:

![image](https://github.com/user-attachments/assets/a3aafb19-0d18-4cf0-995b-02c54cd33eac)

If we change the data color to white, then the whole column will light up:

![image](https://github.com/user-attachments/assets/aa3eaf9e-c8e7-4207-95bb-0edf8b9e1c8d)

In game:

![image](https://github.com/user-attachments/assets/933a2d9d-3b4b-4829-be94-d3d0b120ae8f)

# Conclusion

In the end, when you understand the data pixels and how to set them right, it will be difficult to make something look good from the first try. So i recomend to use a mod for faster skin swaping.
mods which i use for swaping skins:
- [Essential](https://modrinth.com/mod/essential)
- [SkinRestorer](https://modrinth.com/mod/skinrestorer)

Anyway good luck bye bye draw good skins (by the way you can share them in issues, there's a tag for that :3)