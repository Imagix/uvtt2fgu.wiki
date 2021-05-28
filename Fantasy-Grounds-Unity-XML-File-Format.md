Fantasy Grounds Unity (FGU) takes its inputs in two parts:
1. The image file itself, which may be a .jpg or a .png file
2. A .xml file of the same name which contains the lighting and line-of-sight details for the image

## Coordinate system
The coordinates in this file are measured in pixels.

(0, 0) is the middle of the image.

## Line-of-sight xml
```XML
<?xml version="1.0" ?>
<root version="4.1" dataversion="20210302">
```
Boilerplate start of the XML document.  The version refers to which version of Fantasy Grounds that this file supports.
```XML
  <gridsize>256,256</gridsize>
```
Defines how many pixels wide the grid will be.  Copied from the `pixels_per_grid` field in the .dd2vtt file.

```XML
  <occluders>
    <occluder>
      <id>0</id>
      <points>0,1024,0,896.0</points>
    </occluder>
```
Each occluder has an id, which is just an incrementing number.  The points element is an array of pairs of x,y coordinates (so, some multiple of 4 numbers) to draw the line-of-sight line.  This describes drawing a line from point A to point B, point B to point C, point C to point D, etc.
```XML
    <occluder>
      <id>4</id>
      <points>-31.99999999999829,895.9999895425633,-31.99999999999829,639.9999895425633,31.99999999999829,640.0000104574367,31.99999999999829,896.0000104574367</points>
      <toggleable/>
      <closed/>
      <single_sided/>
      <counterclockwise/>
    </occluder>
```
This occluder represents a door.
```XML
    <occluder>
      <id>5</id>
      <points>-31.99999999999829,-670.5001064574367,-31.99999999999829,-865.4999144574365,31.99999999999829,-865.4998935425631,31.99999999999829,-670.5000855425633</points>
      <toggleable/>
      <closed/>
      <allow_vision/>
    </occluder>
```
This occluder represents a window.
  </occluders>
  <lights>
```XML
    <light>
      <id>0</id>
      <position>401.9998720000001,-768</position>
      <color>#ffeccd8b</color>
      <range>5,0.75,10,0.5</range>
      <on/>
    </light>
```
Each occluder has an id, which is just an incrementing number.  This is a light at the described position, with the specified color.  The range element is measured in grid elements, and not pixels.  So the range of this light is bright light up to 5 squares from the origin, with a falloff of 25% (1 - 0.75), then dim light out to 10 squares, with a falloff of 50% (1 - 0.5).
```XML
  </lights>
</root>
```
The standard tail part of the XML document.