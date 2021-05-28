Fantasy Grounds Unity (FGU) takes its inputs in two parts:
1. The image file itself, which may be a .jpg or a .png file
2. A .xml file of the same name which contains the lighting and line-of-sight details for the image

## Line-of-sight xml
```XML
<?xml version="1.0" ?>
<root version="4.1" dataversion="20210302">
```
Boilerplate start of the XML document.  The version refers to which version of Fantasy Grounds that this file supports.
```XML
  <gridsize>256,256</gridsize>
  <occluders>
    <occluder>
      <id>0</id>
      <points>0,1024,0,896.0</points>
    </occluder>
    <occluder>
      <id>1</id>
      <points>0,640.0,0,-670.500096</points>
    </occluder>
    <occluder>
      <id>2</id>
      <points>0,-865.4999039999998,0,-1024</points>
    </occluder>
    <occluder>
      <id>3</id>
      <points>1024,-1024,-1024,-1024,-1024,1024,1024,1024,1024,-1024</points>
    </occluder>
    <occluder>
      <id>4</id>
      <points>-31.99999999999829,895.9999895425633,-31.99999999999829,639.9999895425633,31.99999999999829,640.0000104574367,31.99999999999829,896.0000104574367</points>
      <toggleable/>
      <closed/>
      <single_sided/>
      <counterclockwise/>
    </occluder>
    <occluder>
      <id>5</id>
      <points>-31.99999999999829,-670.5001064574367,-31.99999999999829,-865.4999144574365,31.99999999999829,-865.4998935425631,31.99999999999829,-670.5000855425633</points>
      <toggleable/>
      <closed/>
      <allow_vision/>
    </occluder>
  </occluders>
  <lights>
    <light>
      <id>0</id>
      <position>401.9998720000001,-768</position>
      <color>#ffeccd8b</color>
      <range>5,0.75,10,0.5</range>
      <on/>
    </light>
    <light>
      <id>1</id>
      <position>257.9998720000001,772.0</position>
      <color>#ff4dd569</color>
      <range>5,0.75,10,0.5</range>
      <on/>
    </light>
    <light>
      <id>2</id>
      <position>-1792,1792</position>
      <color>#ff4dd569</color>
      <range>5,0.75,10,0.5</range>
      <on/>
    </light>
  </lights>
</root>
```
