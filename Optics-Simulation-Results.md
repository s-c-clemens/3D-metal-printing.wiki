### Initial Design

The original design used was a checkerboard design of 250 x 250 pixels. A white "X" mark is placed in the upper-right corner to determine any reflection transformations.

![blank](https://github.com/s-c-clemens/3D-metal-printing/assets/31865398/fbc2980c-139e-41ca-96fc-ced7bf280fff)

This gets imported into the Numpy arrays as shown below.

![Image_before](https://github.com/s-c-clemens/3D-metal-printing/assets/31865398/7869b920-fa03-400e-96b2-4d4ba56f7287)

The location of the Numpy array origin is actually in the upper-left, so when the rays pass through the lens doublet, they get reflected across the x and y axes. This results in the upper-left "X" being portrayed in the lower-right.


### Final Distortion Results

![Final_Images](https://github.com/s-c-clemens/3D-metal-printing/assets/31865398/7ae4101f-8f56-42a2-80ad-4f842ad136c8)

Here we cycle through various increasing wavelengths to show the radial distortion increases to a point. Note the location of the white "X" mark has changed to the bottom-right. The outward "barrel" distortion occurs because of the refraction of the rays at the corner points is different than that of the sides. The center four boxes exhibit an inward "pincushion" distortion which is not expected, and we have yet to determine the cause.

### Depicted Ray Tracing

![Ray_Traving_YZ_365nm](https://github.com/s-c-clemens/3D-metal-printing/assets/31865398/89295157-8352-49eb-b7ea-1928a1d85685)

This is a sample raytracing graph of the YZ plane with the predicted focal point. The lens doublet converges the rays to a point not too far from the edge of the lens.