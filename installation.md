# Installation

## Obtaining Python

PyFRAP is written in Python2.7. If you do not have a running Python installation yet, we highly recommend using *Ananconda*. 
*Anaconda* is a Python distribution, bringing almost all packages that PyFRAP needs to run ( *PyQT*, *numpy*, *scipy* , *matplotlib* ,
*colorama* ) in its default installation. Installation instructions on how to install all remaining necessary packages can be found 
[here](#manual) .  *Anaconda* can be downloaded for all three major OSs [here](https://www.continuum.io/downloads). 

## Obtaining Gmsh

PyFRAP relies heavily on [Gmsh](http://www.http://gmsh.info/) for its generation of finite element meshes that are used for PDE 
simulations. If you have [*wget*](https://pypi.python.org/pypi/wget) installed, PyFRAP installation will automatically download 
and install Gmsh. To install *wget*, type

	pip install wget
	
or if you use the *Ananconda* distribution

	conda install pywget
	
## Obtaining PyFRAP

Currently PyFRAP is available as a python package that can easily be downloaded by typing 

	git clone https://github.com/alexblaessle/PyFRAP
	
and installed via:

	python setup.py install --user
	
We highly recommend installing with the *--user* option, since PyFRAP needs to read/write data files in the installation folder. 
In some cases, this might lead to file permission issues. 



Anaconda brings most of the packages PyFRAP requires  , however some packages need
to be installed manually. 


## Manual installation of necessary packages <a name="manual"></a>



### FiPy  <a name="fipy"></a>

*FiPy* is a Python based PDE simulation toolbox. FiPy can be found in the Python Package index ( *pip* ) and thus installed via

	pip install fipy

### Scikit image <a name="skimage"></a>

*Scikit image* is a image manipulation library based on *scipy*. FiPy uses it 

### Linux



### OSX

### Windows
