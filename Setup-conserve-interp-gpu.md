## [Setup conserve interp gpu](#setup-conserve-interp)
[Setup_conserve_interp_gpu](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/fregrid_acc/conserve_interp_acc.c#L40-L41) populates the Interp struct that holds the exchange grid information. The Interp struct is used in do_conserve_interp_order1(2) for data remapping.  If a remap file has been provided by the user, setup_conserve_interp_gpu reads in the remap file and transfers the data to GPU.  If a remap is not provided, setup_conserve_interp_gpu transfers the grid to GPU, computes output grid cell information such as area, creates the exchange grid, populate the Interp struct, and writes out the remap file for future use.

The following outlines the algorithm.

$${\color{#fc6c85}\large{\<\>\<\>\<\>}}$$

:   $${\color{#fc6c85}\mathrm{\Large{for \space each \space output \space grid \space tile \space otile}}}$$ 
* [copy_grid_to_device_acc](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/fregrid_acc/interp_utils_acc.c#L30): 
copy longitudinal and latitudinal grid points for output tile otile to GPU 
* [get_grid_cell_struct_acc](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/libfrencutils_acc/create_xgrid_utils_acc.c#L646-L647):
compute output grid cell vertices, area, longitudinal "center" leftmost (lon_min), rightmost (lon_max), bottommost (lat_min), and topmost (lat_max) vertices; and store information in the output_grid_cells struct.

    : $${\color{#fc6c85}\mathrm{\Large{for \space each \space input \space grid \space tile \space itile}}}$$ 
    * [copy_grid_to_device_acc](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/fregrid_acc/interp_utils_acc.c#L30): 
copy longitudinal and latitudinal grid points for input tile itile to GPU 
    * [get_input_grid_mask_acc](https://github.com/mlee03/FRE-NCtools/blob/master/tools/fregrid_acc/conserve_interp_acc.c#L635-L638):
compute input grid cell mask on GPU.  Input cell with mask value of 0 will be skipped during exchange grid generation.  
    *   [create_upbound_nxcells_arrays_on_device_acc](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/libfrencutils_acc/create_xgrid_acc.c#L34-L41): create arrays approx_nxcells_per_ij1, ij2_start, and ij2_end on device.  These arrays will respectively hold the approximate number of exchange grid cells generated from parent input cell ij1, the first output cell index that overlaps with parent cell ij1, and the last output cell index that overlaps with parent cell ij1.  
    * [[get_upbound_nxcells_2dx2d_gpu | create-xgrid-gpu#get-upbound-nxcells]]  : see link
    * [[get_xgrid_2dx2d_order1(2)_gpu | create-xgrid-gpu#create-xgrid]] : see link
    * [delete array pointers on device](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/fregrid_acc/conserve_interp_acc.c#L129-L131)
* [delete array pointers on device](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/fregrid_acc/conserve_interp_acc.c#L135-L136):  Only the Interp struct remains on the device now. 
* [write_remap_file](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/fregrid_acc/conserve_interp_acc.c#L253-L254) : Update Interp struct on CPU and write remap file.
* [check_area_conservation](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/fregrid_acc/conserve_interp_acc.c#L415-L416): check output area conservation if CHECK_CONSERVE is turned on 

$${\color{#fc6c85}\large{\<\>\<\>\<\>}}$$
