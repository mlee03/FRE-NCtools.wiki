
## [Introduction](#introduction)
[Fregrid_gpu](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/fregrid_acc/fregrid_acc.c) a grid tool available as part of [FRE-NCTools](https://github.com/NOAA-GFDL/FRE-NCtools/tree/main).  It is used to remap data from an input grid to an output grid with computational offloading capabilities to GPUs via OpenACC implementation.  Fregrid_gpu is in development and currently supports the conservative remapping methods. 

$${\color{#fc6c85}\large{\<\>\<\>\<\>}}$$

## [Fregrid_acc algorithm overview](#algorithm-overview)
The main program is defined in [fregrid_gpu.c](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/fregrid_acc/fregrid_acc.c) and is very similar to the original [fregrid](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/fregrid/fregrid.c) program.  For a typical fregrid_gpu usage, users need to provide the following command line arguments: interp_method; input mosaic file; output mosaic file or nlon and nlat for on-the-fly output grid generation; input data files containing the data to be remapped; name of the remapped data output file that will be generated; scalar fields to remap; and the name of the remap file to be generated or read in.  Fregrid_gpu first parses these user arguments, sets the appropriate program flags, and allocates the necessary arrays and structs.  Next, Mosaic and grid files are read in or computed on-the-fly for latxlon output grids; and are stored in Grid_config structs.  Grid cell areas are computed.  Input field metadata are read in and stored.  Output field metadata are set.  [[Setup_conserve_interp | setuup-conserve-interp-gpu#setup-conserve-interp]] is then called to compute the exchange grid and populate the Interp struct where Interp contains the exchange grid information.  Afterwards, for each time point, for each variable, and for each vertical level, [[do_scalar_conserve_interp_gpu | do-scalar-conserve-interp-gpu#do-scalar-conserve-interp]] is called where Interp is used to remap the data on the input grid to the output grid.  

$${\color{#fc6c85}\large{\<\>\<\>\<\>}}$$

This Wiki details key conservative remapping concepts and algorithms in fregrid_gpu, and is organized into the following sections:

* [[Exchange grid]] 
* [[Setup conserve interp gpu]] 
* [[Creating the xgrid gpu]]
* [[Do scalar conserve interp gpu]]

$${\color{#fc6c85}\large{\<\>\<\>\<\>}}$$
