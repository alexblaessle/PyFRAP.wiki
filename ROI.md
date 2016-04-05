# ROIs

PyFRAP allows the user to define arbitrary Regions Of Interest (ROI) to evaluate simulation and analysis results. ROIs in PyFRAP
are defined as ``ROI`` objects and saved in the ``embryo`` objects ``ROIs`` list. If you want to learn more about the ``ROI`` object 
and its capabilities, check out the ``ROI`` API [here](http://pyfrap.readthedocs.org/en/latest/pyfrp.subclasses.html#module-pyfrp.subclasses.pyfrp_ROI) .

## Different ROIs available


## The default ROIs  <a name="defaultROIs"></a>

## What is saved in a ROI?

## The master ROI 

The master ROI is a special ROI in PyFRAP necessary to tell PyFRAP what is actual recorded data and what is "made up" values through rim approximation. Thus generally
one selects the ROI describing the actual region of imaging. 

## Which ROI should I use for fitting?

PyFRAP allows you to use any ROI for fitting simulation results to data analysis results, however not every ROI is a good choice for fitting. A good rule-of-thumb is: The more 
I know about concentration in a ROI, the more suitable it is for fitting. That is, ROIs having the largest overlapping with the imaging regions in general suit well, while ROIs
that have a lot of [external pixels](linktoexternalpixels) or include a lot of mesh nodes that are filled with the [rim concentration](linktorimconcentration) prove to be
bad choices.

In case of of the [default ROIs](#defaultROIs), the ROIs *Slice* and *Bleached Square* generally prove to be the best choice, since 

- *Slice* is covering most of the image (if chosen appropiatly), so most of the available data is included into the fitting, and
- *Bleached Square* generally provides a good recovery curve showing the typical FRAP recovery behaviour.

