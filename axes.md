The axes tool allows you to create a large, red-green-blue, tri-axial coordinate system. Window will remember last used selections.

<img width="333" height="205" alt="axesCreateUI" src="https://github.com/user-attachments/assets/cc91441c-5348-4960-93e5-72672049ec0d" />

## Important
* Axes transformation scale are set to one and size is set by a unitLenCM attribute - if you use the scaleX, scaleY, scaleZ to change size of you axes, measurements taken from the axes may produce unexpected results. It is best to use axAdj to change the size or style of your axes.
* If you change the color of an axes parent, the axes will inherit the color UNLESS you select the shapeNode of the parent and change its color.
* If you accidentally change axes color, simply use axAdj to reset the colors.

### Steps

1. Replace "axes1" with the name you'd like to give your axes in the Name box.
2. Set the size in cm.
3. Select whether you would like Hemi or Full axes (see examples below) using the radio buttons.
4. Select whether you would like axes to be created as a Single Object, or for each axis to be created as a Separate object, using the radio buttons.

*Hemi Axes*

![image](https://github.com/user-attachments/assets/d407cfc2-a31a-40f3-b70c-d2b869853cff)

*Full axes*

![image](https://github.com/user-attachments/assets/087a97a1-f48a-4483-917f-68cfff04c4a6)
