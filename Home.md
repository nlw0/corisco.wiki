Corisco is a monocular vision method to estimate camera orientation. It is based on edgel extraction, and can analyze images with any camera model --- from images with ideal perspective projection or weak radial distortion to fisheye and equirectangular images. The M-estimation technique is used, and the optimization is carried out with the RANSAC and FilterSQP algorithms.

The doctorate thesis that originated Corisco is available for download, but only in Portuguese language [[thesis page on USP system](http://www.teses.usp.br/teses/disponiveis/3/3141/tde-03072013-154035/pt-br.php)]. This Journal article, in English, also presents the technique: [_Corisco: Robust edgel-based orientation estimation for generic camera models_](http://dx.doi.org/10.1016/j.imavis.2013.10.004), N. L. Werneck and A. H. R. Costa. Journal Image and Vision Computing 31(12), pp. 969-981, 2013. (also [here](http://nic.hpavc.net/almoxarifado/imavis2013-final.pdf))

_(Observation: this project used to be hosted on code.google, but Github is now the official repo.)_

![How Corisco works (box diagram)](http://wiki.corisco.googlecode.com/hg/images/chess.png)

## Examples

Here are some examples of Corisco applied to real images. The edgels are represented by small red line segments. They are all the data that is extracted from the image at the beginning of analysis. The result is displayed as the predicted orientations from the estimated solution, and they are generally aligned to the lines from the objects, and to directions of the extracted edgels.

**Perspective projection**

![](http://wiki.corisco.googlecode.com/hg/images/exp1e.png)
![](http://wiki.corisco.googlecode.com/hg/images/exp1o.png)

**Radial distortion**

![](http://wiki.corisco.googlecode.com/hg/images/exp2e.png)
![](http://wiki.corisco.googlecode.com/hg/images/exp2o.png)

**Equirectangular (lat-lon)**

![](http://wiki.corisco.googlecode.com/hg/images/exp3e.png)
![](http://wiki.corisco.googlecode.com/hg/images/exp3o.png)

**Fisheye lens (polar azimuthal equidistant)**

![](http://wiki.corisco.googlecode.com/hg/images/exp4e.png)
![](http://wiki.corisco.googlecode.com/hg/images/exp4o.png)