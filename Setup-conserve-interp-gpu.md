## [Setup conserve interp gpu](#setup-conserve-interp)
[Setup_conserve_interp_gpu](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/fregrid_acc/conserve_interp_acc.c#L40-L41) populates the Interp struct that holds the exchange grid information. The Interp struct is used in do_conserve_interp_order1(2) for data remapping.  If a remap file has been provided by the user, setup_conserve_interp_gpu reads in the remap file and transfers the data to GPU.  If a remap is not provided, setup_conserve_interp_gpu transfers the grid to GPU, computes output grid cell information such as area, creates the exchange grid, populate the Interp struct, and writes out the remap file for future use.

The following outlines the algorithm.

$${\color{#fc6c85}\large{\<\>\<\>\<\>}}$$

` ` $${\color{#fc6c85}\mathrm{\large{for \space each \space output \space grid \space tile \space otile}}}$$ 
* copy longitudinal and latitudinal grid points for output tile otile to GPU 
* compute and store output grid cell information in output_grid_cells struct on GPU.  This information consists of cell vertices, cell area, longitudinal cell “center”, leftmost (lon_min), rightmost (lon_max), bottommost (lat_min), and topmost (lat_max) grid cell vertices.

    ` ` $${\color{#fc6c85}\mathrm{\large{for \space each \space input \space grid \space tile \space itile}}}$$ 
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
