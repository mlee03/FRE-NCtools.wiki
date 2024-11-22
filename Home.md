
## [Introduction](#introduction)
[Fregrid_gpu](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/fregrid_acc/fregrid_acc.c) a post-processing tool available as part of [FRE-NCTools](https://github.com/NOAA-GFDL/FRE-NCtools/tree/main).  It is used to remap data from an input grid to an output grid with 
offloading capabilities to GPUs via OpenACC implementation.  Fregrid_gpu currently supports the conservative remapping schemes. 

$${\color{#fc6c85}\large{\<\>\<\>\<\>}}$$

## [Algorithm Overview](#algorithm-overview)
The main program is defined in [fregrid_gpu.c](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/fregrid_acc/fregrid_acc.c) and is very similar to the original [fregrid](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/fregrid/fregrid.c) program.  For a typical run, users provide the following main command line arguments: interp_method; input mosaic file; output mosaic file or nlon and nlat for on-the-fly output grid generation; input data files with data to be remapped; name of the output data file that will be generated; scalar or vector fields to remap; and the name of the remap file to be written out or to be read in if it is present in the input directory.  Fregrid_gpu parses the arguments, sets appropriate flags, and allocates necessary arrays and structs.  Mosaic and grid files are read in or computed on-the-fly for latxlon output grids, and stored in Grid_config structs.  Grid cell areas are computed.  Input field metadata are read in and stored.  Output field metadata are set.  Then [[setup_conserve_interp | setuup-conserve-interp-gpu#setup-conserve-interp]] is called to populate the Interp struct where Interp contains the exchange grid information.  Afterwards, for each time point, for each variable, and for each vertical level, [[do_scalar_conserve_interp_gpu | do-scalar-conserve-interp-gpu#do-scalar-conserve-interp]] is called where Interp is used to interpolate data.  

$${\color{#fc6c85}\large{\<\>\<\>\<\>}}$$

This wiki explains the key conservative remapping algorithms in fregrid_gpu and is divided into following sections:

* [[Exchange grid]] 
* [[Setup conserve interp gpu]] 
* [[Creating the xgrid gpu]]
* [[Do scalar conserve interp gpu]]

$${\color{#fc6c85}\large{\<\>\<\>\<\>}}$$
