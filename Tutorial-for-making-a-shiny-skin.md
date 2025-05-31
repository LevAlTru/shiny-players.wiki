
![image](https://github.com/user-attachments/assets/cd6cdc18-ca5f-457f-bc82-94d9bd25d917)



Basically this thing works on the pixels with the same color.
That means that you need to specify pixels color and the intensity for its shining.

***

The colors are set in this region of your texture file (the regions marked in red, green and blue are for color picking):



![wer to set de colours](https://cdn.modrinth.com/data/cached_images/d1c9ebe408ae610bd3442d21a9dff80625792c05.png)

***

For setting the shining values, you need to use these spaces:

![wet to set de shining](https://cdn.modrinth.com/data/cached_images/e6eb46cf23660b3eb745bd03a5c327ad09946528.png)

Each shining pixel uses RGB value for the 3 pixels below.
The Red value is used for pixel right below the shining pixel.
The Green value is used for pixels below the Red valued one.
And The Blue value is used in the last one.

Here is an example from one of my skins explaining a little bit more about the shining values:
![example for de shining setting](https://cdn.modrinth.com/data/cached_images/795aa511fc3ab918fcc0edcd15411415341ffaa5.png)

if you did not get that, follow this [page about the data pixels](https://github.com/LevAlTru/shiny-players/wiki/More-about-the-data-pixels-and-how-to-set-them-right)


***

After you have setup everything (or you can do it before everything i don't care if it works) you need to set this pixel at coordinates 56, 7 (counting from the left-up corner) to color known as 'BA24FF' (which is hex values of the color):

![BA24FF](https://cdn.modrinth.com/data/cached_images/adee7d17910d81edf295bccba489b11848342879.png)

And here's the final result!

![looks like trash to be honest....](https://cdn.modrinth.com/data/cached_images/01364b18777cecba374ce886ce254a70130ab75d.png)

It looks like trash, but it works!!!