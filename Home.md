# $\color{#fc6c85}\mathrm{fregrid\\_gpu \space temporary \space documentation}$

**fregrid_gpu** a post-processing tool available as part of FRE-NCTools.  It is used to remap data from an input grid to an output grid with offloading capability to GPU and currently supports the conservative remapping schemes.  There are two main function calls in fregrid_gpu.  First is the call to setup_conserve_interp_gpu.  If a remap file has not been provided, setup_conserve_interp_gpu transfers the grid to GPUs and computes the exchange grid on GPUs.  The resulting exchange grid information is saved to a remap file in Netcdf format.  If a remap file has been provided, setup_conserve_interp_gpu reads in the remap file and transfers the exchange grid information to GPUs.  The second main function is do_scalar_interp_gpu where data is remapped from input to output grid using the exchange grid.

This wiki contains various aspects of conservative remapping and is divided into following sections:
* [exchange grid definition](#exchange-grid)  
* [fregrid_gpu algorithm overview](#fregrid-overview)
* [exchange grid creation algorithm](#exchange-grid-creation) 
* [data interpolation algorithm](#data-interpolation)

## $\color{#fc6c85}\mathrm{exchange \space grid}$
The most computationally intensive component of conservative remapping is the exchange grid creation.  The exchange grid consists of cells formed from the overlap of the input (source) and output (target) grid.  
<p align="center">
<img margin-left="auto" margin-right="auto" src="https://github.com/mlee03/FRE-NCtools/blob/wiki_test/.github/exchange_grid_picture.png">
</p>
In the figure above where the black squares are the output grid cells and the pink squares are the input grid cells, the  polygon formed from the vertices of the output and input grid cells are the exchange grid cells (each colored box is an exchange grid cell).  

For first order conservative methods, data is remapped to the output grid by 
```math
v_j = \sum_i w_{ij} v_i
```
where $$v_j$$ is the data value for output cell $$j$$, and is the weighted sum over data value $$v_i$$ for all input cell $$i$$ that overlaps with output cell $$j$$.  The weights $$w_{ij}$$ represents the fractional contribution of $$v_i$$ in remapping and is given by $$w_{ij} = A_{ij}/A_i$$ where $$A_{ij}$$ is the area of the portion of input cell $$i$$ that overlap with output cell $$j$$, i.e., exchange grid cell area.  

The second order remapping scheme 
```math
v_j = \sum_i w_{ij}\space(v_i + \nabla v_i \dot \Delta r_{ij}) 
```
takes into account first order contributions where $$\nabla v_i$$ is the gradient of $$v_i$$ and $$\Delta r_{ij}$$ is the centroid coordinate differences between input cell $$i$$ and exchange cell $$ij$$. Second order remapping takes longer than first order remapping because of the additional centroid-related computations.

## $\color{#fc6c85}\mathrm{fregrid\\_gpu \space}$

## $\color{#fc6c85}\mathrm{setup\\_conserve\\_interp\\_gpu}$
The following outlines the algorithm in the function _setup_conserve_interp_gpu_ 

**for each output grid tile _otile_** 
* copy longitudinal and latitudinal grid points on _otile_ to device 
* compute and store output grid cell information - cell vertices, cell area, longitudinal cell “center”, leftmost (lon_min), 
  rightmost (lon_max), bottommost (lat_min), and topmost (lat_max) grid cell vertices - on device 

    **for each input grid tile _itile_**
    * copy longitudinal and latitudinal grid points on _itile_ to device
    * compute input grid cell mask on device.  Input cell with mask value of 0 will be skipped during exchange grid generation.  Data for that input cell will not be remapped
    * create arrays _approx_nxcells_per_ij1_, _ij2_start_, and _ij2_end_ on device.  These arrays will respectively hold the approximate number of exchange grid cells generated from parent input cell _ij1_, the first output cell index that overlaps with parent cell _ij1_, and the last output cell index that overlaps with parent cell _ij1_.  These array values will be computed in the function get_upbound_nxcells_2dx2d_gpu and will be used in create_xgrid_2dx2d_gpu
    * call get_upbound_nxcells_2dx2d_gpu (see section sdfsd) 
    * call either create_xgrid_2dx2d_order1_gpu or create_xgrid_2dx2d_order2_gpu and store exchange grid information in the _interp_ struct (see section sdfdf)

At the end of the function, only the _interp_ struct remains on the device.  Exchange grid information is written out to a remap NetCDF file and output grid area conservation is checked.

## $\color{#fc6c85}\mathrm{exchange \space grid \space creation}$
Exchange grid creation in fregrid_gpu differs from fregrid due to race conditions that exist in fregrid.  In fregrid_gpu, _get_upbound_nxcells_2dx2d_gpu_ is called to compute the array values for _approx_nxcells_per_ij1_, _ij2_start_, and _ij2_end_.  _approx_nxcells_per_ij1_ holds the maximum number of exchange grid cells that 

Exchange grid is created with _get_upbound_nxcells_2dx2d_gpu_ and _create_xgrid_2dx2d_order1/2.  The following outlines both algorithms.


[[get_upbound_nxcells_2dx2d_gpu]]

[[do_scapar_conserve_interp_gpu]]