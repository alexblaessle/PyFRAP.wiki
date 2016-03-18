# First Steps

## Launching PyFRAP GUI

PyFRAP comes with comprehensive GUI. To start the GUI, simply go to pyfrp/ and doubleclick on 

	PyFRAP.py
	
or run

	python pyfrp/PyFRAP.py

If you are already in a python session, you can simply run 

	import pyfrp
	pyfrp.main()

## A first peek at the PyFRAP GUI

The PyFRAP GUI is a graphical user interface wrapping most of PyFRAP's features. If you launch PyFRAP for the first time, the GUI 
can be slightly overwhelming. Here we explain the key aspects of the GUI:

![PyFRAPGUI](img/GUIhighlighted.png "PyFRAP GUI highlighted")
	
The PyFRAP GUI can be divided into 4 main parts:

- Highlighted in red on the left is the object bar. All currently loaded projects and experiments are listed here. This makes it easy to quickly 
  navigate between different experiments.
- On the opposite side indicated in pink is the property bar. This bar displays the properties of the currently selected object in the object bar.
  This makes it possible to quickly inspect object properties.
- In the center in yellow is the plot tab panel. All plots within PyFRAP open a new tab in the plot tab panel, making it easy for you to switch 
  and compare between plots.
- In the bottom of the PyFRAP window (green) is the console. The console is a fully running Python console. This gives you as a PyFRAP user
  full customizabilty. You can access all of PyFRAPs modules plus any other PyFRAP module directly, run scripts, or check object properties.
	
## Setup project

PyFRAP comes with a hierarchical data structure. The root structure are *molecules*. *molecule* objects basically just collect
FRAP experiments, so called *embryos*, and then allows you to do statistical comparisons between all included experiments. 

To create a molecule, go to *File --> New Molecule* . You will then be asked to give your molecule a name, such as "sqtGFP_50pg_zebrafish".

## First FRAP analysis with PyFRAP wizard

Now that we created a new project, we can add a new experiment. If you are using PyFRAP for the first time, we highly recommend using
the *PyFRAP wizard*. This wizard will guide you from through setting up a proper FRAP analysis, to the actual analysis, simulation and
fitting. To make use of the wizard, go to *Edit --> PyFRAP Wizard*. We will now guide you through the steps of the wizard.

### Embryo Dialog

In the embryo dialog we can define the most elementary properties of our experiment, such as 

- Name of the experiment
- Folder containing image files of FRAP experiment
- Imaging depth (mu)
- Rate of imaging (s)
- Image resolution

Note that selecting a new data folder will automatically adjust the number of frames and the time the experiment ended.

### Select Geometry

One of PyFRAPs strengths is that it allows you to analyze FRAP experiments in complex 3D geometries. PyFRAP comes with a few 
presets, but is not limited to these. We will soon post an article here on how to set up your own custom geometries.

### Edit Geometry

After selecting a geometry, we can define the parameters crucial to the geometry.

![PyFRAPGeo](img/editGeo.png "PyFRAP GUI Geo")

### Default ROIs

PyFRAP allows you to define arbitrary ROIs in which you can evaluate the intensities of the experiment both in the image analysis and 
simulation. Currently, the default ROIs are based on a circular ROI. Left-click on the image to set the center of the circle. Each 
consecutive click will adjust the radius. Right-click will first delete the radius, then the center.

### ROI manager

When creating the default ROIs, PyFRAP generates a specific set of ROIs that cover the most basic needs for FRAP analysis. You 
can inspect them in the ROI manager and also add new ROIs. An article about the ROI manager and ROIs in general will appear here soon.

![PyFRAPROImanager](img/ROImanager.png "PyFRAP GUI ROI manager")

### Mesh settings

The next step is generating a mesh. Meshes are necessary to discretize the 3-dimensional space for the reaction-diffusion simulations
carried out later. Choosing the right mesh size and properties is not straight-forward and will require experience. Note that if you 
selected one of the preset geometries, you will not have to specify a file path for your mesh file. The mesh file will be automatically
created from the *.geo* file decribing your geometry.

### ROI indexing

When finishing the mesh settings, PyFRAP will start to index all ROIs. That is, PyFRAP will figure out which pixels in the images and
which nodes in the mesh are lying within the specified ROIs. This can take a few seconds, depending on how fine your mesh is.

### Analysis

PyFRAP offers a bunch of different ways how to analyze FRAP image data, such as

- Gaussian/Median Filter for smoothing/denoising
- Imaging irregularity correction via prebleach image or flattening dataset
- Background substraction
- Reduction onto quadrant (experimental!)

![PyFRAPAnalysisSettings](img/analysisSettings.png "PyFRAP GUI analysis settings")

We will soon publish an article here what all of these options mean in detail. 

Pressing *Done* will launch the image analysis. Depending on the amount of images being analyzed and the number of manipluations applied,
this can take up to a few minutes.

### Simulation

Now that we've analyzed the image data, we can simulate the same experiment. Again, finding the perfect settings of the simulation
may take some time and requires experience and most of all knowledge of what you are measuring. You can set the following parameters:

- Diffusion rate D (px^2/s)
- Production (keep at 0.)
- Degradation (keep at 0.)
- Number of simulation steps (keep it roughly 5 times more than the number of images you have.) 
- Time stepping (linear/logarithmic)
- Application of initial conditions (Interpolation generally makes most sense)

Pressing *Done* will launch the simulation. Depending on how fine your mesh is and how many steps you are doing, this can take again a few minutes.

### Fitting

When the simulation is done, we basically just have to bring data and simulation together. For this, we have a multitude of options, such as:

- Name of fit (makes it easier to distinguish between results).
- Optimization algorithm used.
- Lower and upper bounds for diffusion, production and degradation.
- Initial guess for all fitted parameters.
- Which ROI to be used for fitting (generally we want to use the one that describes out bleached region best). 
- Fit production/degradation?
- Pin simulation and analysis results between 0 and 1?

![PyFRAPFitSettings](img/fitoptions.png "PyFRAP GUI fit settings")

Pressing *Done* will start the fitting. If you selected *fit pinned* the pinning dialog will open. If you selected the default ROIs
earlier, the default options set in this dialog will lead to good results. However, again, experience and knowledge of your FRAP experiment
is key to a successful FRAP analysis.

If we are done with fitting, go to *Fitting --> Print Results* to get a output of your FRAP results. The parameter *DOptMu* 
describes the rate of diffusion obtained from your PyFRAP analysis. Going to *Plot Fit* will result in a plot like this:

![PyFRAPFitplot](img/fitPlotted.png  "PyFRAP GUI fit plot")

