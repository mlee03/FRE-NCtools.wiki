
### $\color{#fc6c85}\mathrm{do\\_scalar\\_conserve\\_interp\\_gpu}$
The function **__do_scalar_conserve_interp_gpu__** remaps variables for each time point and for each vertical level.  Do_scalar_conserve_interp_gpu consists of calls to the function get_input_area_weight and the function interp_data_order1 or interp_data_order2.  


### $\color{#fc6c85}\mathrm{get\\_input\\_area\\_weight}$
The function **get_input_area_weight** is used to compute the denominator factor of the remapping weights.  The denominator factor depends on the value of cell_methods metadata value (see Miguels doc).  If cell_methods == mean, the input field data have been averaged over the cell-area.  For consistency and accuracy, the input data needs to be un-averaged and re-averaged by using the input grid cell areas from fregrid.

 For cell_method value of sum, the data do not need to be manipulated and the denominator factor is simply the grid cell area computed from fregrid.  These factors are saved in the _input_area_weight_ and are used in the subsequently called interp_data_order1 or interp_data_order2.

In interp_data_order1, remapped values are computed following the equation in blah section.  The remaining potion of do_scalar_conserve_interp handles the missing_value stuff and averages the output cell data with the cell area if the field metadata is mean.