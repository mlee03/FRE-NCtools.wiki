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

### $\color{#fc6c85}\mathrm{get\\_upbound\\_nxcells\\_2dx2d\\_gpu}$
\#pragma acc data present(long list of arrays that were copied over in setup_conserve_interp_gpu)  <br/>
\#pragma acc data copy (upbound_nxgrid) <br/>
\#pragma acc parallel loop reduction… <br/>
**for each input cell _ij1_**
* get input cell vertices, area computed from the cell vertices, cell longitudinal “center”, and leftmost (lon_min), rightmost (lon_max), bottomost (lat_min), and topmost (lat_max) coordinate values of the cell.
    \#pragma acc loop reduction… <br/>
    **for each output cell _ij2_**
    * get ij2 cell information (same as above) for output cell stored in the output_grid_cells struct compare input and output cell vertices to see if cells overlap. 
    * if cells meet the overlap criteria
        * increment upbound_nxcells
        * increment the count of exchange grid cells created from input cell ij1 (i_approx_xcells_per_ij1)
        * keep track of the first output cell ij2 that overlaps with input cell ij1 (ij2_min)
        * keep track of the last output cell ij2 that overlaps with input cell ij1 (ij2_max)
Store the last three values for each input grid cell <br/>
return upbound_nxcells

### $\color{#fc6c85}\mathrm{create\\_xgrid\\_nxcells\\_2dx2d\\_gpu}$
**for each input cell _ij1_** 
* get cell information (as listed in get_upbound_nxcells)
* compute the index of the first exchange grid cell resulting from ij1 (approx_nxcells_b4_ij1)<br/>
    **for each output cell _ij2_ ranging from _ij2_start[ij1]_ to _ij2_end[ij1]_**
    * get ij2 cell information from output_grid_cell struct
    * if cells meet the overlap criteria 
        * get the vertices and the area of the overlapping polygon 
        * if the area of the exchange grid cell is larger than the threshold
            * store in temporary arrays
            * store exchange grid cell area 
            * store parent cell indices

For conservative second order, centroid values for the exchange grid, information to compute the input cell centroid values 
copy only exchange grid data in the temporary arrays to interp struct compute the centroid distance (differences) between input and exchange grid.

## $\color{#fc6c85}\mathrm{do\\_scalar\\_conserve\\_interp\\_gpu}$
This function is called to remap variables for each timepoint and for each vertical level.  Do_scalar_conserve_interp_gpu consists of calls to get_input_area_weight and interp_data_order1 or interp_data_order2.  

Get_input_area_weight is used to compute the denominator factor of the remapping weights which depends on the cell_methods metadata value of mean or sum (see Miguels doc)  If cell_methods is mean, the input field data are cell area-averaged values.  The grid cell areas that were used for averaging need to be provided for remapping.  In such case, the data needs to be un-averaged and then re-averaged with the grid cell areas computed with fregrid for consistency.  For cell_method value of sum, the data do not need to be manipulated and the denominator factor is simply the grid cell area computed from fregrid.  These factors are saved in the _input_area_weight_ and are used in the subsequently called interp_data_order1 or interp_data_order2.

In interp_data_order1, remapped values are computed following the equation in blah section.  The remaining potion of do_scalar_conserve_interp handles the missing_value stuff and averages the output cell data with the cell area if the field metadata is mean.
