There are quite a few parameters that need to be fine(-ish)-tuned for the force solving process (eg. `pepe.auto.ForceSolve()`) to work. The [documentation](https://jfeatherstone.github.io/pepe/pepe/auto/ForceSolve) lists all of these with brief descriptions; this page goes into more detail about each one.

#### `imageDirectory`

This is the (relative or absolute) path to the directory that contains the images to be analyzed. Will be verified internally, so it can include a trailing '/' or not.

#### `guessRadius`

This is the radius of the particles you are detecting in pixels. Currently (v1.0.0) there is no support for varying the radius, or for detecting particles of multiple sizes, so do your best to get a good estimate of this value.

To find a good value for this parameter, I would recommend using either an image editing software (most have a measure tool, that will tell you a length) or using one of the testing notebooks (eg. [`convolution_test`](https://github.com/Jfeatherstone/pepe/blob/master/notebooks/convolution_test.ipynb)).

#### `fSigma`

This is the stress optic coefficient of the particular photoelastic particles that are being used. This depends on the material, the imaging wavelength, and the thickness (equation below); if you are borrowing this value from a previous study, make sure that all of these variables are the same (or scale properly to account for differences).

<img src="https://render.githubusercontent.com/render/math?math=F_{\sigma} = \lambda / C h">

Note that this value (along with the number of pixels per meter, below) will only affect the scale of the results, not the shape. This means that it may be okay to start with a rough estimate to get qualitative results, and go from there. That being said, some of the optimization bounds are based on physical values (eg. force optimization bounds are capped at 5 Newtons by default) so you may need to adjust these, or use tolerance based bounds if you do not have a reasonable value for this parameter yet.

#### `pxPerMeter`

This is the number of pixels per meter in the images, a function of the camera, lens, and positioning of optics. Note that what might be called "pxPerMeter" in other version of the code may actually be the number of meters per pixel (the inverse); this implementation is true to the name.

An easy way to measure this value (once you have circle detection working well) is to physically measure the diameter of a particle, and then 
divide your `guessRadius` by half of this value.

Note that this value (along with the stress optic coefficient, above) will only affect the scale of the results, not the shape. This means that it may be okay to start with a rough estimate to get qualitative results, and go from there. That being said, some of the optimization bounds are based on physical values (eg. force optimization bounds are capped at 5 Newtons by default) so you may need to adjust these, or use tolerance based bounds if you do not have a reasonable value for this parameter yet.

#### `brightfield`

This value should be `True` if you are using brightfield imaging, and `False` if you are using darkfield imaging.

Brightfield imaging is when the particle is bright by default, and the fringes darken it, and darkfield is the opposite. If there are no forces acting on a particle, is it bright (brightfield) or dark (darkfield)?

#### `contactPadding`

In theory, if and only if the distance between two particles is less than the sum of their radii, they must be in contact.

<img src="https://render.githubusercontent.com/render/math?math=d_{i j} < r_i + r_j">

To account for some error in particle detection/whatever else, we introduce this tolerance (in units of pixels) such that we don't miss any potential contacts.

<img src="https://render.githubusercontent.com/render/math?math=d_{i j} < r_i + r_j + \epsilon">

In general, it is always easier to remove a contact later on, rather than try to add one later (though the latter is possible).

#### `g2MaskPadding`

Due to the usually imperfect particle detection, the edges of particles can sometimes cause artifacts in the gradient squared. This is because they represent a sharp boundary in intensity, and if included in the extent of the particle, the G<sup>2</sup> calculation will overestimate the force.

This parameter is the number of pixels at the edge of the particle to ignore, to avoid such artifacts.

The value can also be less than 1, which would represent the fraction of the radius to ignore at the edge.

#### `contactMaskRadius`

#### `lightCorrectionImage`

#### `lightCorrectionHorizontalMask`

#### `lightCorrectionVerticalMask`

#### `g2CalibrationImage`

#### `g2CalibrationCutoffFactor`

#### `maskImage`

#### `cropXMin`

#### `cropXMax`

#### `peBlurKernel`

#### `imageExtension`

#### `requireForceBalance`

#### `imageStartIndex`

#### `imageEndIndex`

#### `carryOverAlpha`

#### `carryOverForce`

#### `circleDetectionMethod`

#### `circleTrackingKwargs`

#### `circleTrackingChannel`

#### `maxBetaDisplacement`

#### `photoelasticChannel`

#### `forceNoiseWidth`

#### `alphaNoiseWidth`

#### `optimizationKwargs`

#### `performOptimization`

#### `debug`

#### `showProgressBar`

#### `progressBarOffset`

#### `progressBarTitle`

#### `saveMovie`

#### `outputRootFolder`

#### `inputSettingsFile`

#### `pickleArrays`

#### `genFitReport`

#### `outputExtension`