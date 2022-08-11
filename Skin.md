Load skin from file on the drive.

## Example Code:

```py
skin = Skin('template_classic.png', Model.CLASSIC, 'template_cape.png')

doll = skin.paperdoll(Face.FRONT, scale=10.0, renderOverlay=true, renderCape=True)
doll.show()
```

## Arguments:

|argument|value|
|--|--|
|skin_file|A file location to the skin image.|
|model|The skins [Model](./Model)|
|cape_file|A file location to the cape image.|

## Methods:

```py
Skin.bone(bone=new_bone, scale=new_scale)
Skin.bone_face(bone=new_bone, face=new_face, scale=new_scale, angle=new_angle)
Skin.paperdoll(face=new_face, scale=new_scale, renderOverlay=True, renderCape=True)
Skin.show(title=new_title)
Skin.bone_face_imageTk(bone=new_bone, face=new_face, scale=new_scale, angle=new_angle)
```