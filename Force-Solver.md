
This library includes the ability to solve for the vector forces at each contact from a photoelastic image. On this and the following few wiki pages, we review the technique for doing this, some differences when compared to past implementations, and guidelines for choosing parameters.

## Background

## Analytical Response

This is primarily a review of the equations presented in [1], though I have written out the expressions in a more explicit form.

Assuming we are illuminating our particles with monochromatic light, the intensity at any given point within a particle is given by

<img src="https://render.githubusercontent.com/render/math?math=I(x,y) = I_0 \text{sin}^2 \frac{\pi(\sigma_1 - \sigma_2)}{F_\sigma}">

as viewed through a darkfield polariscope, or

<img src="https://render.githubusercontent.com/render/math?math=I(x,y) = I_0 \text{cos}^2 \frac{\pi(\sigma_1 - \sigma_2)}{F_\sigma}">

as viewed through a brightfield polariscope. <img src="https://render.githubusercontent.com/render/math?math=\sigma_1 - \sigma_2"> is the difference in principal stress at the given point, and <img src="https://render.githubusercontent.com/render/math?math=F_\sigma"> is the (wavelength-independent) stress-optic coefficient. The principal stress difference can be written using the components of the stress tensor in 2D as

<img src="https://render.githubusercontent.com/render/math?math=\sigma_1 - \sigma_2 = \sqrt{(\sigma_{xx} - \sigma_{yy})^2 %2B 4 \sigma_{xy}^2}">.

The components of the stress tensor are calculated as

<img src="https://render.githubusercontent.com/render/math?math=\sigma_{xx} = \sum_i{(s_1^i - s_2^i) \text{sin}^2 \left( \eta_i \right)}, \hspace{1cm} \sigma_{yy} = \sum_i{(s_1^i - s_2^i) \text{cos}^2 \left( \eta_i \right)}, \hspace{1cm} \sigma_{xy} = \frac{1}{2} \sum_i{ s_1^i \text{sin} \left( 2 \eta_i \right)}">,

with

<img src="https://render.githubusercontent.com/render/math?math=\eta_i = \text{sgn}\left( v_y^i c_x^i - v_x^i c_y^i \right) \text{arccos}\left(\frac{\vec v_i \cdot \vec c_i}{|\vec v_i|} \right) %2B \beta_i - \alpha_i">

and

<img src="https://render.githubusercontent.com/render/math?math=s_1^i = \frac{-2}{\pi} * f_i * \frac{\vec v_i \cdot \vec c_i}{|\vec v_i|^2}, \hspace{1cm} s_2^i = \frac{1}{\pi R} * f_i * \text{sin}(\alpha_i)">.

<img src="https://render.githubusercontent.com/render/math?math=\vec v"> is the vector from the center of the particle to the force contact, and <img src="https://render.githubusercontent.com/render/math?math=\vec c"> is the chord for a given force. The sums (and the index <img src="https://render.githubusercontent.com/render/math?math=i">) run over every force acting on the particle, characterized by a magnitude <img src="https://render.githubusercontent.com/render/math?math=f_i">, angular position <img src="https://render.githubusercontent.com/render/math?math=\beta_i">, and contact angle <img src="https://render.githubusercontent.com/render/math?math=\alpha_i">.

## Optimization Methods

After making an initial guess about the location, direction, and magnitude of each force acting on the particle, we refine these values using a nonlinear fit to the analytic solution discussed earlier. There are several different possible optimization methods that can be used, which will likely vary in the final accuracy and evaluation speed. In this section, we discuss several of the methods that can be passed to the `pepe.analysis.forceOptimize()` function via the `method` keyword argument.

**tl;dr**

- `method='powell'` can give the highest accuracy (as low as \~.01% error), but evaluation times are long  (\~3000 function calls) and it is not always stable.
- `method='cobyla'` evaluates the fastest (\~50 function calls), but is not as accurate (~%10 error) 
- `method='nelder'` or `method='bfgs'` are the middle of the road with moderate accuracy (\~.1%-1% error) and evaluation time (\~200 function calls)

**Test Cases**

In the following sections, we test the various optimization methods using the same randomly generated set of synthetic data. Of the 20 test cases, there can be anywhere between 2-4 forces acting on the particle, and the initial guesses have been manually verified to be at least somewhat close to the correct answer (they detect all of the forces, etc.). A uniform distribution of noise is added to the images, giving a signal-to-noise ratio of approximately 20:1.

The evaluation times are measured for the optimizations running on my personal laptop (GS65 Stealth Thin 8RE REV:1.0), which has an Intel i7-8750H (12) @ 4.100GHz processor.

## References

[1] Daniels, K. E., Kollmer, J. E., & Puckett, J. G. (2017). Photoelastic force measurements in granular materials. Review of Scientific Instruments, 88(5), 051808. https://doi.org/10.1063/1.4983049

[2] Abed Zadeh, A., Barés, J., Brzinski, T. A., Daniels, K. E., Dijksman, J., Docquier, N., Everitt, H. O., Kollmer, J. E., Lantsoght, O., Wang, D., Workamp, M., Zhao, Y., & Zheng, H. (2019). Enlightening force chains: A review of photoelasticimetry in granular matter. Granular Matter, 21(4), 83. https://doi.org/10.1007/s10035-019-0942-2

[3] Alexander Rodin, A hack for showing LaTeX formulas in GitHub markdown.md. https://gist.github.com/a-rodin/fef3f543412d6e1ec5b6cf55bf197d7b
