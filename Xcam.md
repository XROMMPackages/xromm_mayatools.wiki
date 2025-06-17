Xcam can be used to create reconstructed cameras (MayaCams) in the coordinate space of the calibration object as chosen in XMALab.

![image](https://github.com/user-attachments/assets/91503652-7b39-4054-b146-56ac9633d8ba)

## Steps

1. Before using this tool, export MayaCams 2.0 and undistorted trial images from XMALab. Know which reference calibration frame you used use to set your coordinate space. [link here]
1. Select the number of cameras you want to create using the + and - buttons.
1. Select the MayaCam 2.0 file associated with your reference calibration frame using the ellipses next to the MayaCam File box.
1. Select the first image in your sequence of undistorted trial images using the ellipses next to the Image(s) box.
1. Make sure that "image sequence" is checked if you are trying to import more than one image (e.g., from a video sequence).
1. Rename each camera in the Camera Name box.
1. Repeat steps 3-6 for each camera.
1. Click "import" to create cameras.
1. Click "Close" to exit the dialog box.

N.B., it is good practice to check the positions of the cameras in your Maya scene and make sure they align with both the 3-D worldview in XMALab and your memory of your recording setup.