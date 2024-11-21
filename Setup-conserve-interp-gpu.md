## [Setup conserve interp gpu](#setup-conserve-interp)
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

$${\color{#fc6c85}\large{\<\>\<\>\<\>}}$$

## [Exchange grid creation](#exchange-grid-creation)
Exchange grid creation in fregrid_gpu differs from fregrid due to race conditions that exist in fregrid.  In fregrid_gpu, _get_upbound_nxcells_2dx2d_gpu_ is called to compute the array values for _approx_nxcells_per_ij1_, _ij2_start_, and _ij2_end_.  _approx_nxcells_per_ij1_ holds the maximum number of exchange grid cells that 

Exchange grid is created with _get_upbound_nxcells_2dx2d_gpu_ and _create_xgrid_2dx2d_order1/2.  The following outlines both algorithms.

$${\color{#fc6c85}\large{\<\>\<\>\<\>}}$$
