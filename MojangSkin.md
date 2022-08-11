Load skin from the player's username. Sub-class of [Skin](./Skin). Creates a folder `.cache` that stores all the downloaded skins so it doesn't need to fetch every time the program runs.

## Example Code:

```py
skin = MojangSkin('legopitstop') # Must be a registered username

doll = skin.paperdoll(face=Face.FRONT, scale=10.0, renderOverlay=True, renderCape=True)
doll.show()
```

## Arguments:

|argument|value|
|--|--|
|username|The players Minecraft username. Returns PlayerNotFoundError if the username cannot be found.|

## Methods:

```py
MojangSkin.bone(bone=new_bone, scale=new_scale)
MojangSkin.bone_face(bone=new_bone, face=new_face, scale=new_scale, angle=new_angle)
MojangSkin.paperdoll(face=new_face, scale=new_scale, renderOverlay=True, renderCape=True)
MojangSkin.show(title=new_title)
MojangSkin.bone_face_imageTk(bone=new_bone, face=new_face, scale=new_scale, angle=new_angle)
```