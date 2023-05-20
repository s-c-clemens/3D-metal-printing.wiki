### Initial Design

The original design used was a checkerboard design of 250 x 250 pixels. A white "X" mark is placed in the upper-right corner to determine any reflection transformations.

![blank](https://github.com/s-c-clemens/3D-metal-printing/assets/31865398/fbc2980c-139e-41ca-96fc-ced7bf280fff)

This gets imported into the Numpy arrays as shown below.

![Image_before](https://github.com/s-c-clemens/3D-metal-printing/assets/31865398/7869b920-fa03-400e-96b2-4d4ba56f7287)

The location of the Numpy array origin is actually in the upper-left, so when the rays pass through the lens doublet, they get reflected across the x and y axes. This results in the upper-left "X" being portrayed in the lower-right.


### Final Distortion Results

![Final_Images](https://github.com/s-c-clemens/3D-metal-printing/assets/31865398/7ae4101f-8f56-42a2-80ad-4f842ad136c8)

Here we cycle through various increasing wavelengths to show the radial distortion increases to a point. Note the location of the white "X" mark has changed to the bottom-right. The outward "barrel" distortion occurs because of the refraction of the rays at the corner points is different than that of the sides. The center four boxes exhibit an inward "pincushion" distortion which is not expected, and we have yet to determine the cause. As the wavelength increases in size, the final image gets smaller, because the refractive index of UV light for these media is rather high, so the image converges faster at lower wavelengths than higher ones.


### Depicted Ray Tracing

![Ray_Traving_YZ_365nm](https://github.com/s-c-clemens/3D-metal-printing/assets/31865398/ed2c4f64-9bb5-4d17-b810-e23d9812b89b)

This is a sample ray tracing graph of the YZ plane with the predicted focal point shown. The lens doublet converges the rays to a point not too far from the edge of the lens.


### Focal Point Approximation

![Focal_Points](https://github.com/s-c-clemens/3D-metal-printing/assets/31865398/dfcb4449-f255-42b0-8c62-53af893da504)

This graph is a plot of the predicted focal points from the wavelengths of 365 nm, 405 nm, 436 nm, 488 nm, 707nm, and 1064 nm. The first three wavelengths show a steep increase in focal length, but the latter three show minimal difference in wavelength. This achromatic doublet made by Thorlabs shows good theoretical results for the targeted wavelengths of 488 nm, 707 nm, and 1064 nm which agrees with their website claims. However, this theoretical plot does agree with our suspicion that chromatic aberration still occurs closer to the UV range.
