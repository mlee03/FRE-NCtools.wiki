# $\color{#fc6c85}\mathrm{fregrid\\_gpu \space temporary \space documentation}$

**fregrid_gpu** a post-processing tool available as part of FRE-NCTools.  It is used to remap data from an input grid to an output grid with offloading capability to GPU and currently supports the conservative remapping schemes.  There are two main function calls in fregrid_gpu.  First is the call to setup_conserve_interp_gpu.  If a remap file has not been provided, setup_conserve_interp_gpu transfers the grid to GPUs and computes the exchange grid on GPUs.  The resulting exchange grid information is saved to a remap file in Netcdf format.  If a remap file has been provided, setup_conserve_interp_gpu reads in the remap file and transfers the exchange grid information to GPUs.  The second main function is do_scalar_interp_gpu where data is remapped from input to output grid using the exchange grid.

This wiki contains various aspects of conservative remapping and is divided into following sections:
* [exchange grid definition](#exchange-grid)  
* [fregrid_gpu algorithm overview](#fregrid-overview)
* [exchange grid creation algorithm](#exchange-grid-creation) 
* [data interpolation algorithm](#data-interpolation)

[[Exchange Grid]]

## $\color{#fc6c85}\mathrm{fregrid\\_gpu \space}$

[[setup_conserve_interp_gpu]]

[[get_upbound_nxcells_2dx2d_gpu]]

[[do_scapar_conserve_interp_gpu]]