Operator _hip_roof(..)_ creates a [hip roof](http://en.wikipedia.org/wiki/Hip_roof). At the moment it can be applied to [convex polygons](http://en.wikipedia.org/wiki/Convex_and_concave_polygons) only. Support of concave polygons will be implemented later.

The terms _pitch_, _overhang_ and fascia used by _hip_roof(..)_ are explained on the images below.

_Pitch_:

![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-blender/images/roof/pitch.png)
***
_Soffit_ is a horizontal part of a roof overhang. _Soffit_ is shown with blue color on the image below:

![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-blender/images/roof/soffit.png)
***
_Fascia_ is the vertical part of a roof overhang. _Fascia_ is shown with green color on the image below:

![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-blender/images/roof/fascia.png)
***

Each roof face starts from the corresponding edge of the polygon to which _hip_roof(..)_ is applied.

If pitch, soffit size and fascia size are the same for all edges of the polygon, _hip_roof(..)_ has the signature as in the example below:

```python
hip_roof(
    30, # pitch in degrees
    0.5, # optional: soffit size, default is zero
    face>>RoofFace(), # optional: an operator or a rule for each roof face
    soffit>>Soffit(), # optional: an operator or a rule for each soffit
    fascia>>Fascia(), # optional: an operator or a rule for each fascia
    fasciaSize=0.3 # optional: fascia size, default is zero
)
```