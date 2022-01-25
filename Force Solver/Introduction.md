# Force Solver

This library includes the ability to solve for the vector forces at each contact from a photoelastic image. On this and the following few wiki pages, we review the technique for doing this, some differences when compared to past implementations, and guidelines for choosing parameters.

## Background

## Analytical Response

This is primarily a review of the equations presented in [1], though I have written out the expressions in a more explicit form.

Assuming we are illuminating our particles with monochromatic light, the intensity at any given point within a particle is given by

<img src="https://render.githubusercontent.com/render/math?math=I(x,y) = I_0 \text{sin}^2 \frac{\pi(\sigma_1 - \sigma_2)}{F_\sigma}">

as viewed through a darkfield polariscope, or

<img src="https://render.githubusercontent.com/render/math?math=I(x,y) = I_0 \text{cos}^2 \frac{\pi(\sigma_1 - \sigma_2)}{F_\sigma}">

as viewed through a brightfield polariscope.

## References

[1] Daniels, K. E., Kollmer, J. E., & Puckett, J. G. (2017). Photoelastic force measurements in granular materials. Review of Scientific Instruments, 88(5), 051808. https://doi.org/10.1063/1.4983049

[2] Abed Zadeh, A., Barés, J., Brzinski, T. A., Daniels, K. E., Dijksman, J., Docquier, N., Everitt, H. O., Kollmer, J. E., Lantsoght, O., Wang, D., Workamp, M., Zhao, Y., & Zheng, H. (2019). Enlightening force chains: A review of photoelasticimetry in granular matter. Granular Matter, 21(4), 83. https://doi.org/10.1007/s10035-019-0942-2

[3] Alexander Rodin, A hack for showing LaTeX formulas in GitHub markdown.md. https://gist.github.com/a-rodin/fef3f543412d6e1ec5b6cf55bf197d7b
