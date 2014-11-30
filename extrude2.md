Operator _extrude2(...)_ is used to create complex extrusions. It can be applied to rectangular shapes only.

Operator _extrude2(...)_ is best explained by examples. The original rectangular shape is presented on the image below:

![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-blender/images/extrude2/original_shape.png)

Axis _x_ of the shape coordinate system is oriented along the lower edge of the shape. For _extrude2(...)_ operator the left edge has _x_ coordinate equal to zero and the the right edge has _x_ coordinate equal to _1_.

Let's apply _extrude2(...)_ operator with the following signature:
```python
extrude2(
    0.2, 3,
    0.4, 5,
    cap2>>MyRule() # optional
)
```
![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-blender/images/extrude2/symmetric.png)

The extruded shape consists of a number of rectangular sections and lower and upper caps. By default extrusion is generated along _x_ axis of the shape. By default extrusion is symmetric relative to the coordinate _0.5_. The first extruded section always starts at _x=0_ on the level of the original shape. The last section always finishes at _x=1_ also on the level of the original shape.

The first section in our example goes till _x=0.2_ and _3_ units from the original shape. This explains the first line of arguments _0.2, 3,_ in our example. The next section starts where the previous one finishes. So the second section in our example starts at _x=0.2_ and 3 units from the original shape and finishes at _x=0.4_ and _5_ units from the original shape. This explains the second line of arguments _0.4, 5,_ in our example. Since the extruded shape is symmetric by default, the last section is the symmetric counterpart of the first one. So the last section starts at _x=1-0.2=0.8_ and _3_ units from the original shape and finishes at _x=1_ on the level of the original shape. Similarly the penultimate section is the symmetric counterpart of the second one. So the penultimate section starts at _x=1-0.4=0.6_ and _5_ units from the original shape and finishes at _x=1-0.2=0.8_ and _3_ units from the original shape.

The middle section parallel to the original shape and the rest of the sections till _x=1_ are always generated automatically in the symmetric case.

A coordinate along the original shape can take values beyond _0_ and _1_. A coordinate perpendicular to the original shape can take negative values. If all those coordinates are negative, a niche is generated.

After coordinates for extrusion are defined, rules or operators for some sections or caps can be optionally set. The special word _cap1_ sets a rule or an operator for the lower cap. The special word _cap2_ sets a rule or an operator for the upper cap. The special word _cap_ sets a rule or an operator for both lower and upper caps.

In our example we set a rule _MyRule()_ for the upper cap. That rule applies green color to the upper cap.

It is possible to set a rule or an operator for a specific section in the following way:
```python
extrude2(
    0.2, 3 >>MyRule1(),
    0.4, 5 >>MyRule2(),
    cap2>>MyRule()
)
```
![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-blender/images/extrude2/sections.png)

In the that example the rule _MyRule1()_ is applied to the first section. _MyRule1()_ sets blue color to the first section. Similarly, _MyRule2()_ is applied to the second section. _MyRule2()_ sets yellowish color to the second section. Since the extruded shape is symmetric by default, _MyRule1()_ is also applied to the last section and _MyRule2()_ is also applied to the penultimate one.

After optional rule or operator settings keyword arguments can be optionally set.

All allowed special words to set a rule or an operator and all allowed keyword arguments are listed in the tables below.

##### Allowed special words to set a rule or an operator

Special word | Description
--- | ---
section | A rule or an operator for all rectangular sections.
middle | A rule or an operator for the middle section parallel to the original shape and coming through _x=0.5_. Only applicable to the symmetric case _symmetric=True_.
last | A rule or an operator for the last (closing) section finishing at _x=1_ on the level of the original shape. Only applicable to the non-symmetric case _symmetric=False_. You don't need to specify coordinates _1,0_ for the closing shape in the non-symmetric case.
cap1 | A rule or an operator for the lower cap if _axis=x_ or the left cap if _axis=y_.
cap2 | A rule or an operator for the upper cap if _axis=x_ or the right cap if _axis=y_.
cap | A rule or an operator for both lower and upper caps if _axis=x_ or both left and right caps if _axis=y_.

##### Allowed keyword arguments

Keyword | Default value | Description
--- | --- | ---
symmetric | True | Is the extruded shape symmetric or non-symmetric? In the symmetric case you need to specify only the half of extruded sections starting from _x=0_. The middle section parallel to the original shape and the rest of the sections till _x=1_ are always generated automatically in the symmetric case. You don't need to specify coordinates _1,0_ for the closing shape in the non-symmetric case.
axis | x | Coordinate axis along the original shape. Possible values are _x_ or _y_.
inheritMaterialSection | False | All rectangular sections inherit material of the original shape.
inheritMaterialCap | False | Both caps inherit material of the original shape.
inheritMaterialAll | False | All rectangular sections and both caps inherit material of the original shape.

##### Examples
```python
extrude2(
    0.2, 3,
    0.4, 5,
    section>>SectionRule(),
    cap1>>delete(),
    cap2>>MyRule(),
    symmetric=False
)
```
![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-blender/images/extrude2/symmetric_false_section.png)

_SectionRule()_ sets magenta color.

___

```python
extrude2(
    0.2, 3 >>MyRule1(),
    0.4, 5 >>MyRule2(),
    middle>>MiddleRule(),
    cap1>>delete(),
    cap2>>MyRule()
)
```
![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-blender/images/extrude2/middle.png)

_MiddleRule()_ sets light blue color.

___

```python
extrude2(
    0.2, 3 >>MyRule1(),
    0.4, 5,
    section>>SectionRule(),
    last>>LastRule(),
    cap1>>delete(),
    cap2>>MyRule(),
    symmetric=False
)
```
![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-blender/images/extrude2/symmetric_false_section_last.png)

SectionRule() sets magenta color.
LastRule() sets light blue color.