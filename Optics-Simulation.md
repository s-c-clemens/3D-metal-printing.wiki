The optics simulation was written to simulate an achromatic lens doublet from Thorlabs and determine the theoretical chromatic aberration in the lower wavelengths of 436 nm, 405 nm, and 365 nm. Most of the parameters were taken from manufacturer datasheets or measured values, but the DLP source lens and DMD distance to lens is unknown. For these reasons, we made the assumption to have the light emitted from the DLP lens to be collimated directly from the DMD. We simulated light as rays since the spacing between rays was in the micrometer range and constructive/destructive interference would not occur.

To simulate the pixel locations, the center of each micromirror was considered to be the physical location of each 'pixel'. This made it easier to plot points on surfaces accordingly. (See Figure 1-3 from [TI DLP® LightCrafter™ 4500 Evaluation Module](https://www.ti.com/tool/DLPLCR4500EVM) user's guide for more information)

# Simulating the Refraction

### Step 1
![Step 1](https://github.com/s-c-clemens/3D-metal-printing/assets/31865398/8ff1f31e-59c0-412f-a4a2-06d7bc9351ee)

Determine (x, y, z) coordinates of point $P$. The x and y locations are known as the pixel x and y locations in the DMD array, as we have stated that assumption above. The z location is determined by manipulating the sphere equation as follows: $z = L - \sqrt{R_1^2 - x^2 - y^2} + R_1$

### Step 2
![Step 2](https://github.com/s-c-clemens/3D-metal-printing/assets/31865398/0ac4dae2-b0c4-487c-9113-689dca36da81)

Construct vector $\vec{r_P}$ that goes from the z-axis at point $z = L + t_{c1} - R_2$ to point $P$ (shown in red).

### Step 3
![Step 3](https://github.com/s-c-clemens/3D-metal-printing/assets/31865398/9d57487f-cf6e-4dec-a07a-244b2f0e6308)

Distance $R_2$ from the z-axis point to the surface of the right-side of the lens (blue) is known for all points since it's radius 2.

### Step 4
![Step 4](https://github.com/s-c-clemens/3D-metal-printing/assets/31865398/72cdc49a-1a84-491f-8375-2a0bf1eb0a59)

Calculate angle $\theta_2$ using Snell's Law given the refractive indices of air and the lens material (green) at a given wavelength.

### Step 5
![Step 5](https://github.com/s-c-clemens/3D-metal-printing/assets/31865398/761cf3b1-f022-4018-b9ed-6c3306119073)

Calculate angle $\theta_P$ using the dot product between the negative normal $\hat{n}_1$ and $\vec{r_P}$ (green).

### Step 6
![Step 6](https://github.com/s-c-clemens/3D-metal-printing/assets/31865398/ff26eda4-9281-4269-9f3e-d4fefd8ff426)

Calculate angle $\theta_R = \theta_2 + \theta_P$ (green).

### Step 7
![Step 7](https://github.com/s-c-clemens/3D-metal-printing/assets/31865398/afbf0f53-df00-48ca-9130-b34a53daa94c)

Calculate distance $d$ that the ray travels using the [Law of Sines](https://en.wikipedia.org/wiki/Law_of_sines) given side $R_2$, side $|\vec{r_P}|$, and angle $\theta_R$ (S-S-A method). [Fermat's Principle](https://en.wikipedia.org/wiki/Fermat%27s_principle) tells us that all three sides will reside on the same plane of incidence, which is why we can use the given angle $\theta_R$.

### Step 8
![Step 8](https://github.com/s-c-clemens/3D-metal-printing/assets/31865398/219720e0-2bbc-43f5-bfdb-e192ce5d4364)

Once we have determined the final distance that the ray travels inside the first lens, we switch to cylindrical coordinates where $r = \sqrt{x^2 + y^2}$. Angle $\theta_{rp}$ is calculated using the dot product of $\vec{r_p}$ and $\hat{z}$. Then, angle $\theta_{ri}$ is calculated and used to determine angle $\theta_d$.

### Step 9
![Step 9](https://github.com/s-c-clemens/3D-metal-printing/assets/31865398/355e3d3c-7b3e-4c10-b202-ec815b60d850)

From $\theta_d$ we can determine $d_z$ and $d_r$. These are added or subtracted to the incident ray location point $P$ to determine the distance traveled in z and r, respectively.

### Step 10
![Lens Refraction](https://github.com/s-c-clemens/3D-metal-printing/assets/31865398/c796496d-a96f-4980-8cf7-bcf104d7b2bf)

We repeat steps 4 through 9 for the second lens, and once we have all the surface points on the right side of lens 2 we determine the image created at a distance L2 from the lens. We iterate all steps through each of the million or so pixels to plot them as they go along each surface and the final location.

### Credit
This process and these scripts were created by Scott Clemens and Eric Everett for a final project in PHY 432 at Arizona State University.