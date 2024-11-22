
## [Introduction](#introduction)
[Fregrid_gpu](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/fregrid_acc/fregrid_acc.c) a post-processing tool available as part of [FRE-NCTools](https://github.com/NOAA-GFDL/FRE-NCtools/tree/main).  It is used to remap data from an input grid to an output grid with 
offloading capabilities to GPUs via OpenACC implementation.  Fregrid_gpu currently supports the conservative remapping schemes. 

$${\color{#fc6c85}\large{\<\>\<\>\<\>}}$$

## [Algorithm Overview](#algorithm-overview)
The main program in fregrid_gpu is very similar to the original fregrid program.

Two main functions are called in fregrid_gpu: [setup_conserve_interp_gpu](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/fregrid_acc/fregrid_acc.c#L917) and [do_scalar_interp_gpu](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/fregrid_acc/fregrid_acc.c#L975-L976).  Setup_conserve_interp_gpu follows two different paths depending on the presence of a remap file.  If a remap file is not provided by the user, grid data is transferred to the GPU and exchange grid is computed on the GPU.  Then the resulting exchange grid information is saved to a remap file as a NetCDF file.  If a remap file has been provided, setup_conserve_interp_gpu reads and transfers the exchange grid information to GPU.  Setup_conserve_interp_gpu must be called before do_scalar_interp_gpu.  In do_scapar_interp_gpu, the data on the input grid is remapped to the output grid.

$${\color{#fc6c85}\large{\<\>\<\>\<\>}}$$

This wiki explains the main conservative remapping algorithms in fregrid_gpu and is divided into following sections:

* [[Exchange Grid]] 
* [[setup_conserve_interp_gpu]] 
* [[get_upbound_nxcells_2dx2d_gpu]]
* [[do_scapar_conserve_interp_gpu]]

$${\color{#fc6c85}\large{\<\>\<\>\<\>}}$$
