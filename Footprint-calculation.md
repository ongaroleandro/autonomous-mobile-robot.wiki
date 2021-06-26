The shape of the robot is a half circle with a rectangular bit stuck on top:

![footprint_axis](https://github.com/ongaroleandro/autonomous-mobile-robot/blob/main/media/footprint_axis.png)

With the Cartesian equation of a circle we can calculate a set of points for the bottom half the robot. These points will be expressed with respect to the X1,Y1 coordinate axis. Our robot uses the X2,Y2 axis, so we will need to map these points to the robot axis.

Luckily, this is pretty straightforward. We need to take the dot-product of each point with the rotation matrix from frame X1,Y1 to X2,Y2. This rotation matrix is simply the projection of the X1,Y1 frame onto the X2,Y2 frame. The first column of this rotation matrix will be the projection of the X1-axis onto the X2-axis and the Y2-axis. The second column is the projection of the Y1-axis onto the X2-axis and the Y2-axis. This gives us:

![rotation_matrix](https://github.com/ongaroleandro/autonomous-mobile-robot/blob/main/media/footprint_rotmat.png)
 
And thus the points expressed with respect to the X1,Y1 frame can be mapped to the X2,Y2 frame as follows:

![mapping](https://github.com/ongaroleandro/autonomous-mobile-robot/blob/main/media/footprint_equatation.png)

The python code to calculate the points:

```python
import numpy as np 

R = 0.15
RotMat = np.array([[0, 1], [-1, 0]])
footprint = []

i = -0.15
while True:
	if i > 0.15:
		break

	y= -np.sqrt(R**2 - i**2)

	dotp = np.dot(RotMat, np.transpose(np.array([round(i, 2), round(y, 2)])))
	footprint.append([dotp[0], dotp[1]])
        
        i += 0.01
```
This gives us the following points of the robot footprint (expressed with respect to the robot axis X2 and Y2):

![footprint_circle_points](https://github.com/ongaroleandro/autonomous-mobile-robot/blob/main/media/footprint_circle_points.png)

The points start at the red square and end at the magenta triangle.

Now we only need the two top corners of our footprint:

![footprint_all_points](https://github.com/ongaroleandro/autonomous-mobile-robot/blob/main/media/footprint_all_points.png)

These we can simply append to the list ourselves:

```python
footprint.append([0.05, -0.15])
footprint.append([0.05, 0.15])
```

So our final footprint is:

```python
[[0.0, 0.15], [-0.05, 0.14], [-0.07, 0.13], [-0.09, 0.12], [-0.1, 0.11], [-0.11, 0.1], 
 [-0.12, 0.09], [-0.13, 0.08], [-0.13, 0.07], [-0.14, 0.06], [-0.14, 0.05], [-0.14, 0.04], 
 [-0.15, 0.03], [-0.15, 0.02], [-0.15, 0.01], [-0.15, 0.0], [-0.15, -0.01], [-0.15, -0.02], 
 [-0.15, -0.03], [-0.14, -0.04], [-0.14, -0.05], [-0.14, -0.06], [-0.13, -0.07], [-0.13, -0.08], 
 [-0.12, -0.09], [-0.11, -0.1], [-0.1, -0.11], [-0.09, -0.12], [-0.07, -0.13], [-0.05, -0.14], 
 [0.0, -0.15], [0.05, -0.15], [0.05, 0.15]]
```

