Operator _extrude2(...)_ is used to create complex extrusions. It can be applied to rectangular shapes only.

Operator _extrude2(...)_ is best explained by examples. The original rectangular shape is presented on the image below:

![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-blender/images/extrude2/original_shape.png)

Axis X of the shape coordinate system is oriented along the lower edge of the shape. For _extrude2(...)_ operator the left edge has x coordinate equal to zero and the the right edge hase x coordinate equal to 1.

Let's apply _extrude2(...)_ operator with the following signature:
```python
@rule
extrude2(
    0.2, 3,
    0.4, 5,
    cap2>>MyRule() # optional
)
```
![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-blender/images/extrude2/symmetric.png)
