
## [Do scalar conserve interp gpu](#do-scalar-conserve-interp)
The function [do_scalar_conserve_interp_gpu](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/fregrid_acc/conserve_interp_acc.c#L466) remaps the specified field variables for each time point and for each vertical level at a time.  Following fregrid, fregrid_gpu only regrids data with cell_methods metadata value of SUM or MEAN.  Once the function is invoked from fregrid_gpu, arrays such as p_field_data is malloc-ed and created on the GPU.  Note p_field_data is a pointer to the data member in field_out.  A pointer was required to avoid complications of de-referencing issues in an OpenACC directive.  The function [[get_input_area_weight | do-scalar-conserve-interp-gpu#get-input-area-weight]] is called before [[interp_data_order1(2) | do-scalar-conserve-interp-gpu#interp-data]].  The end portion of do_scalar_conserve_interp_gpu handles MISSING_VALUE output data as well as averaging output data over the output grid cell area for cell_methods == mean.  The regridding data is copied to the CPU and deleted from the GPU.

$${\color{#fc6c85}\large{\<\>\<\>\<\>}}$$

## [Get input area weight](#get-input-area-weight)
The function [get_input_area_weight](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/fregrid_acc/conserve_interp_acc.c#L635) computes the elements of array input_area_weight on GPUS.  The fractional values stored in this array will depend on the value of cell_methods.  As detailed in the document linked [here](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/docs/remapping_algorithm_cell_methods_measures.pdf), if cell_methods == mean, the input field data had been averaged over the cell area.  To get the total cell value, the data needs to be un-averaged by multiplying the input field data with the input grid cell areas that were used for the averaging.  These area values should be provided by the user.  Such considerations are not necessary for cell_methods == sum.  The numerator for input_area_weight will then be either one or input grid cell area that was provided by the user.  The denominator factor will hold the denominator factor of the remapping weights as explained [[here | exchange-grid#remapping]], _i.e._, the input grid cell area computed in fregrid_gpu using the same method to compute the exchange grid cell area.

$${\color{#fc6c85}\large{\<\>\<\>\<\>}}$$

## [Interp_data_order1(2)](#interp-data)

The function [interp_data_order1](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/fregrid_acc/conserve_interp_acc.c#L672) for the first order scheme and [interp_data_order2](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/fregrid_acc/conserve_interp_acc.c#L708) for the second order scheme finally remaps the data following the equation specified in the [[Exchange grid | exchange-grid#remapping]] page.  
Input data is transferred to the GPU before executing the loop over each exchange grid cell.  The [atomic update](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/fregrid_acc/conserve_interp_acc.c#L699-L702) usage resolves the race condition resulting from more than one input grid cells overlapping with the output grid cell.

$${\color{#fc6c85}\large{\<\>\<\>\<\>}}$$
