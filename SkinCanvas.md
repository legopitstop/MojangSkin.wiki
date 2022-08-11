A widget for [tkinter](https://tkdocs.com/) to add a skin to the screen with reconfigurability. Subclass to [Canvas](https://tkdocs.com/tutorial/canvas.html)

## Example Code:

```py
root = Tk()

skin = MojangSkin('legopitstop')

canvas = SkinCanvas(master=root, scale=10.00, width=500, height=500)
canvas.create_paperdoll(x=100,y=100, skin=skin, face=Face.FRONT, tag='my_tag')

# If `tag` is not defined in paperdoll you can just use the bone name to bind to it. with tag `my_tag.head`. without tag `head`
# Bind to all bones
canvas.tag_bind('my_tag', '<Button-1>', lambda e: print('my_tag'))

# Bind to bone
canvas.tag_bind('my_tag.head', '<Button-1>', lambda e: print('head'))
canvas.tag_bind('my_tag.torso', '<Button-1>', lambda e: print('torso'))
canvas.tag_bind('my_tag.arms', '<Button-1>', lambda e: print('arms')) # You can also use `my_tag.left_arm`
canvas.tag_bind('my_tag.legs', '<Button-1>', lambda e: print('legs'))
canvas.tag_bind('my_tag.cape', '<Button-1>', lambda e: print('cape'))

canvas.grid(row=0,column=0)
root.mainloop()
```

## Arguments:

|argument|value|
|--|--|
|master|The root window to add the widget to|
|scale|The scale of the skin|
|kw|Addiotnal args for the canvas.|

## Methods:

```py
SkinCanvas.create_bone(x=new_x, y=new_y, skin=new_skin, bone=new_bone, angle=new_angle, tag=new_tag, **kw)
SkinCanvas.create_paperdoll(x=new_x, y=new_y, skin=new_skin, face=new_face, renderOverlay=True, renderCape=True, tag=new_tag, **kw)
```