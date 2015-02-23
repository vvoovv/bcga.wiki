## Installation
Install Blender from [blender.org](http://www.blender.org/download/) if you don't have it yet.

Download the latest version of the addon from [here](https://github.com/vvoovv/prokitektura-blender/archive/master.zip) and install it via the usual Blender way:
* _File → User Preferences... → Addons → Install from File..._
* Find the file in your file system and press _Install from File..._ button
* Enable the addon by checking the _Enable an addon_
* [Download](https://github.com/vvoovv/prokitektura-examples/archive/master.zip) example prokitektura rule sets and unpack the zip archive

## Example rule set
Take a look at the [video](https://www.youtube.com/watch?v=GixKhqrdANs) to see how the example rule set [simple01.py](https://github.com/vvoovv/prokitektura-examples/blob/master/examples/simple01.py) works.

Let's try it ourselves. Activate _Prokitektura_ tab in the Blender Tool shelf. Set the path to the _simple01.py_ in the input field _Rule file_ with the help of the Blender file dialog.

The easiest way to set a building 2D outline is via the _Footprint_ combo box:

![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-blender/images/footprint1.png)

![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-blender/images/footprint2.png)

Just select a desired size of the initial building footprint and it will be created in the Blender 3D view along with directional light sources. For the purpose of our tutorial select _rectangle 35x15_.

If you are an experienced Blender user, you can create your own building outline. Note, that the default unit of length of Prokitektura is meter. It is also assumed that one Blender unit is equal to one Prokitektura unit. So it doesn't make sense to apply the rule set _simple01.py_ to the default Blender square, since it is too small (2x2 Blender units). Try to apply some scaling to it, so either of its dimensions is equal to at least 10 Blender units.

Press _Apply Prokitektura rule_ to apply the selected rule set _simple01.py_ to the selected building outline. Try to change some parameters listed in the Blender operator panel as shown in the video.

Now let's take a closer look at the rule set [simple01.py](https://github.com/vvoovv/prokitektura-examples/blob/master/examples/simple01.py).

The file starts from the block

```python
height = param(random(20, 40))
groundFloorHeight = param(4)
floorHeight = param(3.5)
tileWidth = param(3)
wallColor = param("#fefefe")
roofColor = "#eeeeee"
```

Here we set some values for the variables used in the rules below. The modifier _param_ defines the related variable as accessible from outside. The values for those variables can be changed in the Blender operator panel. Note, that the variable _roofColor_ does not have the modifier _param_, so it is not presented it the Blender operator panel. Also note, that originally the value for the variable _height_ is chosen randomly between 20 and 40.

![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-blender/images/simple01_01.png)

Everything starts from a 2D building outline. A set of small Python functions called rules is applied to generate a 3D model of the building. Each subsequent rule refines the model and adds additional details. Every rule must have a **@rule** decorator. The initial rule is often called _Begin_. It extrudes the 2D building outline and passes the execution to the next rule called _Building_.

```python
@rule
def Begin():
    extrude(height)
    Building()
```

![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-blender/images/simple01_02.png)

___

```python
@rule
def Building():
    decompose(
        front>>FrontFacade(),
        side>>SideFacade(),
        top>>Roof()
    )
```

The _Building_ rule decomposes the extruded 3D shape into a front face, a number of side faces and a top face. The execution is passed to the rules _FrontFacade_, _SideFacade_ and _Roof_ respectively. Here is the list of valid selectors (or keywords) for the _decompose_ operator: _front_, _back_, _left_, _right_, _top_, _bottom_, _side_, _all_. The direction of the face normal in the 3D shape coordinate system is used to determine if the face should be classified as _front_, _back_, _left_, _right_, _top_ or _bottom_ one. The execution is passed to the rule related to the _side_ selector if the face is classified as _front_, _back_, _left_, _right_ one, **and** the related selector is not present in the _decompose_ operator. The execution is passed to the rule related to the _all_ selector, if a more relevant selector is not present in the _decompose_ operator.

_extrude_ operator is often accompanied by _decompose_ operator. It is possible to include selectors for _decompose_ operator inside _extrude_ operator. So we could rewrite our _Begin_ rule in the following way:
```python
@rule
def Begin():
    extrude(height,
        front>>FrontFacade(),
        side>>SideFacade(),
        top>>Roof()
    )
```
As an additional exercise try to replace the original version of _Begin_ rule with the "optimized" one. Note that _Building_ rule becomes unnecessary in that case.

___

![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-blender/images/simple01_03.png)

```python
@rule
def FrontFacade():
    texture("MarekSeamlessBrick003.jpg", 0.5, 0.5)
    split(y,
        groundFloorHeight>>GroundFloor(),
        repeat(flt(floorHeight)>>Floor())
    )

@rule
def SideFacade():
    color(wallColor)
    split(y,
        groundFloorHeight>>Floor(),
        repeat(flt(floorHeight)>>Floor())
    )
```

Floors are cut in the _FrontFacade_ and _SideFacade_ rules via the _split_ operator in the vertical direction. First, the ground floor with the height equal to _groundFloorHeight_ is cut. Normally, a front facade has a special design of its ground floor, unlike the other facades which have just an ordinary design of their ground floors. So the execution for the ground floor is passed to the _GroundFloor_ rule in the _FrontFacade_ and to the _Floor_ rule in the _SideFacade_.

Next, the repetitive splits (that's why we have the modifier _repeat(...)_ in the _split_ operator) are performed to cut the ordinary floors. All remaining space in the vertical direction is used to produce those cuts. But what is the size of a single cut? _floorHeight_? Not really! Notice the modifier _flt(...)_. It means floating size. So _floorHeight_ gives only approximate height of the ordinary floor. The combination of the _repeat(...)_ and _flt(...)_ modifiers means that the actual value for _floorHeight_ is calculated in that way, so the number of repetitive splits is equal to a whole number. The execution is passed to the rule _Floor_ for each ordinary floor.

We intentionally skipped the operators _texture(...)_ and _color(...)_. It is time to discuss them. The operator _texture(...)_ assigns the specified texture to the current shape and to all child shapes. It has the following signature:

	texture(image, realWidth, realHeight)

Here _image_ is the image file name in the _assets_ directory next to the Prokitektura rules file. _realWidth_ and _realHeight_ are the width and the height of the texture image in the Prokitektura global coordinate system. Both _realWidth_ and _realHeight_ are expressed in the Prokitektura units (i.e. in meters). Texture image and related uv-coordinates are inherited by all child shapes unless overridden by another _texture(...)_ or _color(...)_ call. In accordance with that fact, all floors in the front faced are textured with the image [MarekSeamlessBrick003.jpg](https://github.com/vvoovv/prokitektura-examples/blob/master/examples/assets/MarekSeamlessBrick003.jpg).

Similarly, the operator _color(...)_ sets the specified color (namely, diffuse color) for the current shape. The color is inherited by all child shapes unless overridden by another _texture(...)_ or _color(...)_ call. In accordance with that fact, all floors of all side facades are colored in grey (_#fefefe_).

___

![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-blender/images/simple01_04.png)

```python
@rule
def GroundFloor():
    texture("MarekBrick002.jpg", 0.5, 0.5)
    split(x,
        1>>SideWall(),
        repeat(flt(tileWidth)>>Tile()),
        flt(tileWidth)>>EntranceTile(),
        1>>SideWall()
    )
```

Let's see what the rule _GroundFloor_ does. First, we override the texture [MarekSeamlessBrick003.jpg](https://github.com/vvoovv/prokitektura-examples/blob/master/examples/assets/MarekSeamlessBrick003.jpg) with the texture [MarekBrick002.jpg](https://github.com/vvoovv/prokitektura-examples/blob/master/examples/assets/MarekBrick002.jpg). The new texture is applied to the ground floor of the front facade and to all its child shapes. Then we have the _split_ operation performed in the horizontal direction. A small margin (1 meter) is set on the left and on the right. The execution for the margin is passed to the rule _SideWall_. The remaining space is split into sections with approximate width _tileWidth_ (note the use of _flt(...)_ modifier). We use the rightmost section for the entrance. The remaing space is split into a number of ordinary sections used for windows. Note again the use of the combination of the _repeat(...)_ and _flt(...)_ modifiers to ensure that the number of repetitive splits is equal to a whole number.

___

![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-blender/images/simple01_05.png)

```python
@rule
def Tile():
    split(x,
        flt(1),
        2>>split(y, 1, 1.5>>Window(), flt(1)),
        flt(1)
    )

@rule
def EntranceTile():
    split(x,
        flt(1)>>DoorWall(),
        2>>split(y, 2.5>>Door(), flt(2)>>DoorWall()),
        flt(1)>>DoorWall()
    )
```

Let's start from the rule _EntranceTile_. It cuts a door in the rightmost section of the ground floor. First, we split the shape into 3 parts in the horizontal direction. The width of the middle part is equal to 2 meters. The remaing space on the left and on the right will be used for the door wall to be defined in the rule _DoorWall_. Note the use of _flt(...)_ modifier to define a floating size for a cut. The middle part is in turn split into 2 parts in the vertical direction. The lower part with the height 2.5 meters will be used for a door to be defined in the rule _Door_. The rest of the space will be used for the upper part to be defined in the rule _DoorWall_. Note again the use of _flt(...)_ modifier to define a floating size for a cut.

The content of the rule _Tile_ should be now quite clear. The middle part is split into 3 parts here. Note that we don't supply a rule for the most of cut definitions. If no rule is given for a cut definition, the cut is simply done without any subsequent action on the cut. A material, if any, is simply inherited from the parent shape in that case.

___

![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-blender/images/simple01_06.png)

```python
@rule
def Window():
    texture("MarekPlainWindow00003.jpg")

@rule	
def Door():
    texture("431px-PL20F1SzczecinPlasticDoorRed.jpg")

@rule
def SideWall():
    texture("MarekBrick004.jpg", 0.625, 0.625)

@rule
def DoorWall():
    texture("MarekBrick004.jpg", 0.625, 0.625)
```

We need to consider the rules _Window_, _Door_, _SideWall_, _DoorWall_ to finish the ground floor of the front facade.

In the rule _Window_ we set the texture [MarekPlainWindow00003.jpg](https://github.com/vvoovv/prokitektura-examples/blob/master/examples/assets/MarekPlainWindow00003.jpg) for a window. Note that we don't specify the width and the height of the texture image in the Prokitektura global coordinate system. In this case the width and the height are assumed to equal to the width and height of the related shape (i.e. the window). So the texture image will be stretched or shrunk accordingly to fit the image to the related shape.

Similarly we set the texture [431px-PL20F1SzczecinPlasticDoorRed.jpg](https://github.com/vvoovv/prokitektura-examples/blob/master/examples/assets/431px-PL20F1SzczecinPlasticDoorRed.jpg) for the door.

The rule _SideWall_ and _DoorWall_ override the previously set textures with the texture [MarekBrick004.jpg](https://github.com/vvoovv/prokitektura-examples/blob/master/examples/assets/MarekBrick004.jpg).

The other rules in the [simple01.py](https://github.com/vvoovv/prokitektura-examples/blob/master/examples/simple01.py) should be clear now.

Here is what we get at the end:

![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-blender/images/simple01_07.png)

Note, that the same set of rules can be applied to a more complex 2D building outline:

![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-blender/images/simple01_08.png)


## Donations
If you like Prokitektura, please consider making a donation:

[![Please donate](https://www.paypalobjects.com/en_US/GB/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=ZZ7CHNYKWYYZE)