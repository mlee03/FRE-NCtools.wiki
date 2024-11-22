## [Setup conserve interp gpu](#setup-conserve-interp-gpu)
[Setup_conserve_interp_gpu](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/fregrid_acc/conserve_interp_acc.c#L40-L41) populates the Interp struct that holds the exchange grid information. The Interp struct is used in [[do_conserve_interp_order1(2) | do-conserve-interp-gpu#interp-data]] for data remapping.  If a remap file has been provided by the user, setup_conserve_interp_gpu reads in the remap file and transfers the data to GPU.  If a remap is not provided, setup_conserve_interp_gpu transfers the grid to GPU, creates the exchange grid, populates the Interp struct, and writes out the remap file for future use.

$${\color{#fc6c85}\large{\<\>\<\>\<\>}}$$

## [Algorithm differences between CPU and GPU](#algorithm-changes)
In the CPU and GPU version of setup_conserve_interp, [create_xgrid_2dx2d_order1(2)](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/libfrencutils/create_xgrid.c#L621-L624) and [create_xgrid_2dx2d_order1(2)_gpu](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/libfrencutils_acc/create_xgrid_acc.c#L135-L143) are the key functions that are invoked.  Adding GPU parallelization to the original CPU version introduces a race condition where there are inter-thread dependency in [incrementing nxgrid](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/libfrencutils/create_xgrid.c#L808)  The number of exchange grid cells is not known beforehand and is counted as they are formed.  The variable nxgrid keeps track of the count and is incremented for each formation.  At the end, nxgrid represents the total number of exchange grid cells.  

Parallelizing the outer loop that iterates over each input grid cell, and parallelizing the inner loop that iterates over each output grid cell will lead to inter-thread dependencies where more than one thread will increment nxgrid simultaneously.  OpenACC provides the _reduction_ clause to overcome this issue.  With _reduction(+:nxgrid)_, each thread increments its private copy of nxgrid.  At the end of the OpenACC kernel, nxgrid is summed over all private nxgrid values from each thread and will give the correct number of exchange grid cells.  However, nxgrid is also used as the [array index](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/libfrencutils/create_xgrid.c#L813-L819) to store exchange grid cell information as they are formed.  With the _reduction_ clause, information will not be stored correctly in the shared arrays when each thread uses its private copy of nxgrid.

Alternatively, the _atomic_ directive can be used to resolve the race condition.  However with this implementation, the resulting GPU version of create_xgrid_2dx2d_order1(2) takes much longer than the CPU version.

Thus a new algorithm was implemented for GPU version exchange grid creation.  In the new algorithm, [[get_upbound_nxgrid_2dx2d | create-xgrid-gpu#get-upbound-nxcells]] is called first to get the approximate number of exchange grid cells that is formed from input cell $$ij1$$, the index of the first output grid cell that overlaps with $$ij1$$, and the index of the last output grid cell that overlaps with $$ij1$$.  From the approximate number of exchange grid cells for each ij1 cell, an approximate value of nxgrid (which turns out to be an upper bound to nxgrid) can be obtained and this value can be used to malloc arrays that will hold the exchange grid information.  In addition, having the approximate values will provide approximate array index for the first exchange grid cell that is formed from cell $$ij1$$.  Then in create_xgrid_2dx2d_gpu, only the outer loop iterating over the input grid cells is parallelized.  The inner loop is not parallelized and executes sequentually.  However, the iteraction is limited to start from the first output cell that overlaps with ij1 and end with the last output cell that overlaps with ij1.

Lastly, the macro MAXXGRID that is used in the CPU setup_conserve_interp is not used in GPU setup_conserve_interp_gpu.  The [arrays](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/fregrid/conserve_interp.c#L128-L134) temporarily holding the exchange grid information are malloc-ed to be the size of MAXXGRID, where [MAXXGRID](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/libfrencutils/create_xgrid.h#L23-L27) is a macro value set to 1e6 for a MPI-parallelized run or 1e5 if not running parallel with MPI.  For large systems, users frequently run into errors where nxgrid becomes larger than MAXXGRID and the arrays need to be larger in size.  The program exits prematurely in this situation.  In the GPU version, array sizes can be approximated from get_upbound_nxgrid_2dx2d and arrays are malloc-ed to be large enough to hold information for all exchange grid cells.

$${\color{#fc6c85}\large{\<\>\<\>\<\>}}$$

## [Algorithm overview](#algorithm-overview)

**for each output grid tile otile**  
* [copy_grid_to_device_gpu](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/fregrid_acc/interp_utils_acc.c#L30): 
copy longitudinal and latitudinal grid points for output otile to GPU 
* [get_grid_cell_struct_gpu](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/libfrencutils_acc/create_xgrid_utils_acc.c#L646-L647):
compute output grid cell vertices, area, longitudinal "center" leftmost (lon_min), rightmost (lon_max), bottommost (lat_min), and topmost (lat_max) vertices; and store information in the output_grid_cells struct.  This struct is used to check if the input and output grid cells for computational efficiency.  Such information is generated on-the-fly for the input grid.  

    **for each input grid tile itile**
    * [copy_grid_to_device_gpu](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/fregrid_acc/interp_utils_acc.c#L30): 
copy longitudinal and latitudinal grid points for input itile to GPU 
    * [get_input_grid_mask_gpu](https://github.com/mlee03/FRE-NCtools/blob/master/tools/fregrid_acc/conserve_interp_acc.c#L635-L638):
compute input grid cell mask on GPU.  Input cell with mask value of 0 will be skipped during exchange grid generation.  
    *   [create_upbound_nxcells_arrays_on_device_acc](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/libfrencutils_acc/create_xgrid_acc.c#L34-L41): create arrays approx_nxcells_per_ij1, ij2_start, and ij2_end on device.  These arrays will respectively hold the approximate number of exchange grid cells generated from parent input cell ij1, the first output cell index that overlaps with parent cell ij1, and the last output cell index that overlaps with parent cell ij1.  
    * [[get_upbound_nxcells_2dx2d_gpu | create-xgrid-gpu#get-upbound-nxcells]]  : see llink
    * [[create_xgrid_2dx2d_order1(2)_gpu | create-xgrid-gpu#create-xgrid]] : see link
    * [delete input array pointers on device](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/fregrid_acc/conserve_interp_acc.c#L129-L131)
* [delete output array pointers on device](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/fregrid_acc/conserve_interp_acc.c#L135-L136):  only the Interp struct remains on the device now. 
* [write_remap_file](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/fregrid_acc/conserve_interp_acc.c#L253-L254) : update Interp struct on CPU and write remap file.
* [check_area_conservation](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/fregrid_acc/conserve_interp_acc.c#L415-L416): check to see if the exchange grid covers the entire output grid to within a tolerance if the CHECK_CONSERVE flag has been set 

$${\color{#fc6c85}\large{\<\>\<\>\<\>}}$$
