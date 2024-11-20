$\color{#fc6c85}\mathrm{fregrid\\_gpu}$ a post-processing tool available as part of FRE-NCTools.  It is used to remap data from an input grid to an output grid with offloading capabilities to GPU.  $\color{#fc6c85}\mathrm{fregrid\\_gpu}$ currently supports the conservative remapping schemes.  Two main function are called in $\color{#fc6c85}\mathrm{fregrid\\_gpu}$: setup_conserve_interp_gpu and do_scalar_interp_gpu.  

Setup_conserve_interp_gpu follows two different paths depending on the presence of a remap file.  If a remap file is not provided by the user, grid data is transferred to the GPU and exchange grid is computed on the GPU.  The resulting exchange grid information is saved to a remap file in a Netcdf format.  If a remap file has been provided, setup_conserve_interp_gpu reads and transfers the exchange grid information to GPU.  Setup_conserve_interp_gpu must be called before do_scalar_interp_gpu.  In do_scapar_interp_gpu, the data on the input grid is remapped to the output grid.

This wiki contains various aspects of conservative remapping and is divided into following sections:
* [[Exchange Grid]] 
* [[setup_conserve_interp_gpu]] 
* [[get_upbound_nxcells_2dx2d_gpu]]
* [[do_scapar_conserve_interp_gpu]]

