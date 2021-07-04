Dungeondraft's dd2vtt file format is a JSON document containing a single JSON object.

## Coordinate System

The coordinates in this file are measured in grid intersections.

(0, 0) is the top-left of the image.

## Sample file
Note that the image has been truncated in the interests of keeping this wiki page to a reasonable size.

```JSON
{
	"format": 0.2,
```
Format 0.2 appears to correspond to v1.0.1.3.  0.3 seems to be 1.0.2.1
```JSON
	"resolution": {
		"map_origin": {
			"x": 0,
			"y": 0
		}
```
This becomes non-0,0 if the image has been cropped during export.  All other coordinates will have to be adjusted by these values later when converting to FGU's format.
```JSON
		"map_size": {
			"x": 10,
			"y": 10
		},
```
The dimensions of this map.  This does not get directly translated into the xml document, but is necessary to establish the origin in the Fantasy Grounds coordinate system.
```JSON
		"pixels_per_grid": 256
```
The number of pixels in each grid unit.  This will be used to convert every coordinate point in the document, as well as it being encoded into the `gridsize` element in the xml document so that Fantasy Grounds will know how to draw the grid.
```JSON
	},
	"line_of_sight": [
		[
			{
				"x": 5,
				"y": 1
			},
			{
				"x": 5,
				"y": 1.5
			}
		]
	],
```
This is a sequence of points representing a wall.  Each line_of_sight element gets converted into an `occluder` element, with the translated coordinates put into the `points` element.
```JSON
        "objects_line_of_sight": [
                [
                        {
                                "x": 5.982422,
                                "y": 8.607422
                        },
                        {
                                "x": 5.935547,
                                "y": 8.630859
                        },
                ],
```
This is a sequence of points representing an object which blocks line of sight..  Each objects_line_of_sight element gets converted into an `occluder` element, with the translated coordinates put into the `points` element.  Essentially the same as a wall.
```JSON
	"portals": [
		{
			"position": {
				"x": 5,
				"y": 2
			},
			"bounds": [
				{
					"x": 5,
					"y": 1.5
				},
				{
					"x": 5,
					"y": 2.5
				}
			],
			"rotation": 1.570796,
			"closed": true,
			"freestanding": false
		},
```
This is a door.  The `position` isn't used, but the `bounds` are used as a line representing the door.  This line gets expanded into a rectangle.  `closed` being true gets translated into a door in the xml document.  Rotation is measured in radians.
```JSON
		{
			"position": {
				"x": 5,
				"y": 8
			},
			"bounds": [
				{
					"x": 5,
					"y": 7.619141
				},
				{
					"x": 5,
					"y": 8.380859
				}
			],
			"rotation": 1.570796,
			"closed": false,
			"freestanding": false
		}
```
This represents a window.  This behaves essentially like the door above, except that the `closed` value being false makes this a window.
```JSON
	],
	"environment": {
		"baked_lighting": false,
		"ambient_light": "ffffffff"
	},
```
Currently unused.
```JSON
	"lights": [
		{
			"position": {
				"x": 6.570312,
				"y": 8
			},
			"range": 5,
			"intensity": 1,
			"color": "ffeccd8b",
			"shadows": true
		}
	],
```
This is a light source centered at the `position`.
```JSON
	"image": "iVBORw0KGgoAAAAN..."
}
```
The png image of the map, encoded in base64.