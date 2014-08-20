## Installation
Download the latest version of the addon from [here](https://github.com/vvoovv/prokitektura-blender/archive/master.zip) and install it via the usual Blender way:
* _File → User Preferences... → Addons → Install from File..._
* Find the file in your file system and press _Install from File..._ button
* Enable the addon by checking the _Enable an addon_
* Download an example prokitektura rule set [simple01.py](https://github.com/vvoovv/prokitektura-examples/blob/master/examples/simple01.py)

## Example rule set
Take a look at the [video](http://www.youtube.com/watch?v=qmpAsEqm6mk) to see how the example rule set [simple01.py](https://github.com/vvoovv/prokitektura-examples/blob/master/examples/simple01.py) works.

Let's try it ourseves. Activate _Prokitektura_ tab in the Blender Tool shelf. Set with the help of the Blender file dialog the path to the _simple01.py_ for the input field _Rule file_. Select a building 2D outline. Press _Apply Prokitektura rule_ to apply the selected rule set _simple01.py_ to the selecte building outline. Try to change some parameters listed in the Blender operator panel as shown in the video.

Now let's take a closer look at the rule set [simple01.py](https://github.com/vvoovv/prokitektura-examples/blob/master/examples/simple01.py).

![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-blender/images/simple01_01.png)

```python
@rule
def Lot():
	extrude(height)
	Building()
```

![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-blender/images/simple01_02.png)

```python
@rule
def Building():
	decompose().into(
		front>>FrontFacade(),
		side>>SideFacade(),
		top>>Roof()
	)
```

![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-blender/images/simple01_03.png)

```python
@rule
def FrontFacade():
	split(y).into(
		groundFloorHeight>>GroundFloor(),
		repeat(flt(floorHeight)>>Floor())
	)

@rule
def SideFacade():
	split(y).into(
		groundFloorHeight>>Floor(),
		repeat(flt(floorHeight)>>Floor())
	)
```

![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-blender/images/simple01_04.png)

```python
@rule
def GroundFloor():
	split(x).into(
		1>>Wall(),
		repeat(flt(tileWidth)>>Tile()),
		flt(tileWidth)>>EntranceTile(),
		1>>Wall()
	)
```

![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-blender/images/simple01_05.png)

![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-blender/images/simple01_06.png)