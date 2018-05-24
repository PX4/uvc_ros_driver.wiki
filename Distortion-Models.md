To take the bending effects of lenses, especially those with a high field of view (FOV), most accurately into account, different distortion models have been introduced over the years. uvc ros driver supports two of those models: 

* the **radtan model**
* the **equidistant model**

Both models are based on the following intrinsic [parameters](https://github.com/PX4/uvc_ros_driver/wiki/parameters) derived from the [calibration](https://github.com/PX4/uvc_ros_driver/wiki/calibration):

* focal length <a href="https://www.codecogs.com/eqnedit.php?latex=f_{cx},&space;f_{cy}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f_{cx},&space;f_{cy}" title="f_{cx}, f_{cy}" /></a> 
* principal point <a href="https://www.codecogs.com/eqnedit.php?latex=p_{cx},&space;p_{cy}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p_{cx},&space;p_{cy}" title="p_{cx}, p_{cy}" /></a>
* distortion coefficients <a href="https://www.codecogs.com/eqnedit.php?latex=k_{c1},&space;k_{c2},&space;k_{c3},&space;k_{c4}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?k_{c1},&space;k_{c2},&space;k_{c3},&space;k_{c4}" title="k_{c1}, k_{c2}, k_{c3}, k_{c4}" /></a>

The following models will describe a method of deduction of a pixel's position in the incoming distorted image from the given parameters with respect to the specific model characteristics.

## Radtan Model
The radtan model is primarily targeted towards lenses with a low FOV up to 100° as the model itself treats the incident rays as unbent and corrects minor distortions with the obtained distortion coefficients both radially (parameters _k<sub>c1</sub>, k<sub>c2</sub>_) and tangentially (parameters _k<sub>c3</sub>, k<sub>c4</sub>_).

* <a href="https://www.codecogs.com/eqnedit.php?latex=x_{dist,&space;corr}&space;=&space;\left(\frac{x_{sh}}{f_{cx}}&space;\right)\left(\left(&space;1&plus;\rho_{corr}&space;\right)&plus;\Delta&space;x\right)\cdot&space;f&space;&plus;&space;p_{cx}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?x_{dist,&space;corr}&space;=&space;\left(\frac{x_{sh}}{f_{cx}}&space;\left(&space;1&plus;\rho_{corr}&space;\right)&plus;\Delta&space;x\right)\cdot&space;f_{cx}&space;&plus;&space;p_{cx}" title="x_{dist, corr} = \left(\frac{x_{sh}}{f_{cx}} \right)\left(\left( 1+\rho_{corr} \right)+\Delta x\right)\cdot f_{cx} + p_{cx}" /></a>

* <a href="https://www.codecogs.com/eqnedit.php?latex=y_{dist,&space;corr}&space;=&space;\left(\frac{y_{sh}}{f_{cy}}&space;\left(&space;1&plus;\rho_{corr}&space;\right)&plus;\Delta&space;y\right)\cdot&space;f_{cy}&space;&plus;&space;p_{cy}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?y_{dist,&space;corr}&space;=&space;\left(\frac{y_{sh}}{f_{cy}}&space;\left(&space;1&plus;\rho_{corr}&space;\right)&plus;\Delta&space;y\right)\cdot&space;f_{cy}&space;&plus;&space;p_{cy}" title="y_{dist, corr} = \left(\frac{y_{sh}}{f_{cy}} \left( 1+\rho_{corr} \right)+\Delta y\right)\cdot f_{cy} + p_{cy}" /></a>

## Equidistant Model
The equidistant model reflects the nature of physical lenses better and can thus be applied for fish-eye lenses up to 170°. Like other commonly used models the equidistant model's distortion depends on the incidence angle of incoming rays. For the following calculations, the average focal length <a href="https://www.codecogs.com/eqnedit.php?latex=f=\left(&space;f_{cx}&plus;f_{cy}&space;\right)/2" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f=\left(&space;f_{cx}&plus;f_{cy}&space;\right)/2" title="f=\left( f_{cx}+f_{cy} \right)/2" /></a> of the focal lengths in x and y direction will be used. Due to the fact that most camera sensors use square pixels, they are usually very similar.

<a href="https://www.codecogs.com/eqnedit.php?latex=r_{dist}&space;=&space;f\cdot\theta&space;=&space;f\tan^{-1}\sqrt{\left(&space;\frac{x_{sh}}{f}\right&space;)^2&plus;\left(&space;\frac{y_{sh}}{f}\right&space;)^2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?r_{dist}&space;=&space;f\cdot\theta&space;=&space;f\tan^{-1}\sqrt{\left(&space;\frac{x_{sh}}{f}\right&space;)^2&plus;\left(&space;\frac{y_{sh}}{f}\right&space;)^2}" title="r_{dist} = f\cdot\theta = f\tan^{-1}\sqrt{\left( \frac{x_{sh}}{f}\right )^2+\left( \frac{y_{sh}}{f}\right )^2}" /></a>

Additionally the distortion coefficients compensate the model's insufficiencies and lens imperfections. In contrast to the radtan model there are no tangential corrections.

* <a href="https://www.codecogs.com/eqnedit.php?latex=x_{dist,&space;corr}=(x-p_{cx})\frac{\rho_{dist}}{\rho_{undist}}(1&plus;&space;c_{corr})&plus;p_{cx}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?x_{dist,&space;corr}=x_{sh}\frac{\rho_{dist}}{\rho_{undist}}(1&plus;&space;\rho_{corr})&plus;p_{cx}" title="x_{dist, corr}=(x-p_{cx})\frac{\rho_{dist}}{\rho_{undist}}(1+ c_{corr})+p_{cx}" /></a>

* <a href="https://www.codecogs.com/eqnedit.php?latex=y_{dist,&space;corr}=(y-p_{cy})\frac{\rho_{dist}}{\rho_{undist}}(1&plus;&space;c_{corr})&plus;p_{cy}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?y_{dist,&space;corr}=y_{sh}\frac{\rho_{dist}}{\rho_{undist}}(1&plus;&space;\rho_{corr})&plus;p_{cy}" title="y_{dist, corr}=(y-p_{cy})\frac{\rho_{dist}}{\rho_{undist}}(1+ c_{corr})+p_{cy}" /></a>

