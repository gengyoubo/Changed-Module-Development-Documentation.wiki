This is a tutorial for people contributing to changed to set up how to set up their own special form, this tutorial will write about the principles of special form implementation.
# SpecialLatex.java
The very first behavior starts with the fromJSON method of PatreonBenefits, its main behavior is to read the forms/index.json file, but alas it's not in the resources file, it's on some other github repository of LtxProgrammer.
# github
https://github.com/[LtxProgrammer/patreon-benefits](https://github.com/LtxProgrammer/patreon-benefits/tree/main)/tree/main
If you look at index.json you will see the format like this：
```
{
  "version": X,
  "forms": [
    {
      "location": "",
      "particles": [ "X", "X", "X", "X", "X" ],
      "shadowsize": X,
      "width": X,
      "height": X,
      "animation": { "swimtail": X },
      "primaryColor": "X",
      "secondaryColor": "X",
      "version": X,
      
      "variant": {
        "groundSpeed": X,
        "swimSpeed": X,
        "breatheMode": "X"
      }
    }
```
location：Player's UUID <br>
particles：particle effect <br>
shadowsize：The extent to which shadows are enlarged or reduced <br>
width：Width of the entity <br>
height：Height of the entity <br>
animation：Whether to enable swimming animation for entities <br>
primaryColor：primaryColor <br>
secondaryColor：secondaryColor <br>
groundSpeed：Speed of travel per second (e.g. if you write 2 it's 2 squares per second) <br>
swimSpeed：Swimming speed per second (e.g. if you write 2 it's 2 squares per second) <br>
breatheMode：Organisms can breathe in water, air, or other environments. （You can refer to this link for details: https://github.com/LtxProgrammer/Changed-Minecraft-Mod/wiki/Transfur-Variants#breathe-mode）<br>
In the from folder there are a number of folders named after the player's UUID.Although customized, the main components are armor_inner.json, armor_outer.json, model.json, texture.png. What do they all do? <br>
The armor_inner.json file is used to define the inner model of the armor, usually related to the inner parts of the armor, such as the materials, decorations, or additional details of the items inside. <br>
The armor_outer.json file is used to define the outer model of an armor. It usually represents the appearance and details of the armor, such as the shell, ornaments, or decorative parts of the armor, which interact directly with the player's external model and are often visible. <br>
model.json is how the entity is composed. <br>
texture.png is the image of the entity. <br>
Then on read, get its variant as special/form_(player's UUID).<br>
Since it's on the github repository to get the special latex, if you're not connected to the internet you won't be able to get the file, and you won't be able to get your own special latex.
