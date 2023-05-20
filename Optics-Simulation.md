The optics simulation was written to simulate an achromatic lens doublet from Thorlabs and determine the theoretical chromatic aberration in the lower wavelengths of 436 nm, 405 nm, and 365 nm. Most of the parameters were taken from manufacturer datasheets or measured values, but the DLP source lens and DMD distance to lens is unknown. For these reasons, we made the assumption to have the light emitted from the DLP lens to be collimated directly from the DMD. We simulated light as rays since the spacing between rays was in the micrometer range and constructive/destructive interference would not occur.

To simulate the pixel locations, the center of each micromirror was considered to be the physical location of each 'pixel'. This made it easier to plot points on surfaces accordingly. (See Figure 1-3 from [TI DLP® LightCrafter™ 4500 Evaluation Module](https://www.ti.com/tool/DLPLCR4500EVM) user's guide for more information)

# Simulating the Refraction

### Step 1
![Step 1](https://github.com/s-c-clemens/3D-metal-printing/assets/31865398/8ff1f31e-59c0-412f-a4a2-06d7bc9351ee)
Determine (x, y, z) coordinates of point $P$.

### Step 2
![Step 2](https://github.com/s-c-clemens/3D-metal-printing/assets/31865398/0ac4dae2-b0c4-487c-9113-689dca36da81)
Construct vector $\textbf{r}_P$ that goes from the z-axis at point $z = L + t_{c1} - R_2$ to point $P$ (shown in red).

### Step 3
![Step 3](https://github.com/s-c-clemens/3D-metal-printing/assets/31865398/9d57487f-cf6e-4dec-a07a-244b2f0e6308)
Distance $R_2$ from the z-axis to the surface of the right-side of the lens is known (blue) since it's radius 2.

### Step 4
![Step 4](https://github.com/s-c-clemens/3D-metal-printing/assets/31865398/72cdc49a-1a84-491f-8375-2a0bf1eb0a59)
Calculate angle $\theta_2$ using Snell's Law given the refractive indices of air and the lens material (green).

### Step 5
![Step 5](https://github.com/s-c-clemens/3D-metal-printing/assets/31865398/761cf3b1-f022-4018-b9ed-6c3306119073)
Calculate angle $\theta_P$ using the dot product between the negative normal $\hat{n}_1$ and $\vec{r}_P$ (green).
