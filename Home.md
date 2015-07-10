# Welcome to the twoPhotonVessels wiki!

Update this later. The simplified workflow as a schematic shown there:

![Analysis pipeline](https://dl.dropboxusercontent.com/u/6757026/githubFigures/vesselAnalysis_pipeline.png)

The segmentation could be done for example with level sets which would give us implicit model (e.g. <a href="dx.doi.org/10.1007/978-0-387-09749-7_13">Ségonne and Fischl 2015</a>) of the vessel shape possibly eliminating the need to do the volumetric (voxel-based) surface extraction using the <a href="http://www.eriksmistad.no/marching-cubes-implementation-using-opencl-and-opengl/">Marching Cubes</a> algorithm or some other similar algorithm (see for example <a href="http://dx.doi.org/10.1007/s10846-014-0155-1">Wiemann et al., 2015</a>)

We can also think whether it is the best to register the stacks from different time points using point clouds or the meshed vessels. And whether we need the registration at all for quantitative analysis, but it could be nice for visualization of the BBB leakage for example. The meshed reconstruction could be then refined in <a href="https://www.youtube.com/watch?v=gd-C3CTCMe4">Rhinoceros 3D</a> or in <a href="https://www.youtube.com/watch?v=vbHSg1Zffr8">Blender</a> using <a href="http://docs.mcneel.com/rhino/5/help/en-us/properties/texturemapping.htm">texture</a> and <a href="http://wiki.blender.org/index.php/Doc:2.4/Manual/Textures/Influence/Material/Bump_and_Normal">bump</a> maps (can be maybe borrowed from <a href="http://www.stlfinder.com/?search=blood+vessel">ready-made vessel models</a>)