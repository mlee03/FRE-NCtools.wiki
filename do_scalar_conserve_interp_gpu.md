
### $\color{#fc6c85}\mathrm{do\\_scalar\\_conserve\\_interp\\_gpu}$
The function **__do_scalar_conserve_interp_gpu__** remaps variables for each time point, for each vertical level.  Do_scalar_conserve_interp_gpu consists of calls to the function get_input_area_weight and the function interp_data_order1 or interp_data_order2.  


### $\color{#fc6c85}\mathrm{get\\_input\\_area\\_weight}$
The function **get_input_area_weight** returns 

used to compute components in the remapping weights.  The input data field values need to be a g


needs to be a  

The denominator factor depends on the value of cell_methods metadata.  As described in the document linked [here](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/docs/remapping_algorithm_cell_methods_measures.pdf), if cell_methods == mean, the input field data has been averaged over the cell area.  To get the cell global value, the data needs to be un-averaged by multiplying the input field data with the input grid cell areas that were used for the averaging.  These area values should be provided by the user.  Such considerations are not needed for other cell_methods value such as sum.



In both 

the data do not need to be manipulated and the denominator factor is simply the grid cell area computed from fregrid.  These factors are saved in the _input_area_weight_ and are used in the subsequently called interp_data_order1 or interp_data_order2.

In interp_data_order1, remapped values are computed following the equation in blah section.  The remaining potion of do_scalar_conserve_interp handles the missing_value stuff and averages the output cell data with the cell area if the field metadata is mean.