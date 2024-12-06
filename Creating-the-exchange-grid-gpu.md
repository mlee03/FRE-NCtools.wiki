## [Creating the exchange grid](#creating-the-exchange-grid)
The [get_upbound_nxcells_2dx2d_gpu](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/libfrencutils_acc/create_xgrid_acc.c#L34-L41) function needs to be called before [create_xgrid_2dx2d_conserve1_gpu](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/libfrencutils_acc/create_xgrid_acc.c#L135-L143) or [create_xgrid_2dx2d_conserve2_gpu](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/libfrencutils_acc/create_xgrid_acc.c#L283-L292).  Get_upbound_nxcells_2dx2d_gpu provides the size of the arrays that need to be malloc-ed for create_xgrid_2dx2d_gpu; the starting and ending indices for the inner loop execution in create_xgrid_2dx2d_gpu; and array indices for storing exchange grid information.  The following outlines the algorithm for get_upbound_nxcells_2dx2d_gpu and create_xgrid_2dx2d_order1.  The logic of create_xgrid_2dx2d_order2 is very similar to that in create_xgrid_2dx2d_order1 and contains additional computation for centroid points.  Create_xgrid_2dx2d_oder2 is currently being optimized for better performance and is not outlined here.

$${\color{#fc6c85}\large{\<\>\<\>\<\>}}$$

## [Get_upbound_nxcells_2dx2d_gpu algorithm overview](#get-upbound-algorithm-overview)

$$\color{#fc6c85}\large{\text{\\#pragma acc data present/copy/copyin/copyout ...}}$$<br/> 
$$\color{#fc6c85}\large{\text{\\#pragma acc parallel loop reduction(sum:upbound\\_nxcells) ...}}$$<br/> 
**for each input cell ij1**
* get input cell vertices, area computed from the cell vertices, cell longitudinal “center”, and leftmost (lon_min), rightmost (lon_max), bottomost (lat_min), and topmost (lat_max) coordinate values of the cell.
    <br/><br/>$$\color{#fc6c85}\large{\text{\\#pragma acc parallel loop reduction(+:upbound\\_nxcells) reduction(min:ij2\\_min)}}$$
    $$\color{#fc6c85}\large{\text{\qquad\qquad\qquad\qquad\qquad\qquad\qquad reduction(max:ij2\\_max) reduction(+:i\\_approx\\_xcells\\_per\\_ij1...)}}$$<br/> 
    **for each output cell ij2**
    * get ij2 cell information (same as above) stored in the output_grid_cells struct 
    * check if cells overlap ([[see diagram | create-the-xgrid-additional-information]]) 
    * if cells overlap 
        * upbound_nxcells++
        * i_approx_xcells_per_ij1++ : increment the count of exchange grid cells created from input cell ij1 
        * ij2_min = min(ij2_min, ij2: keep track of the first output cell ij2 that overlaps with input cell ij1 
        * ij2_max = max(ij2_max, ij: keep track of the last output cell ij2 that overlaps with input cell ij1 

* Store information: $$\space$$ approx_nxcells_per_ij1[ij1] = i_approx_xcells_per_ij1, $$\space$$ ij2_start[ij1] = ij2_min, $$\space$$ ij2_end[ij1] = ij2_max  <br/>

return upbound_nxcells;

$${\color{#fc6c85}\large{\<\>\<\>\<\>}}$$

## [Create xgrid 2dx2d gpu algorithm overview](#create-xgrid-algorithm)
$$\color{#fc6c85}\large{\text{\\#pragma acc data present/copy/copyin/copyout ...}}$$<br/> 
$$\color{#fc6c85}\large{\text{\\#pragma acc parallel loop...}}$$<br/> 
**for each input cell ij1**
* int ixcell=0: initialize ixcell that will keep track of the number of exchange grid cells formed from cell ij1 
* get cell information (as listed in get_upbound_nxcells)
* compute approx_nxcells_b4_ij1.  This value is the array index of the first exchange grid cell formed from ij1 and is the
 cumulative sum of approx_nxgrid_per_ij1 values over all cells before ij1.
    <br/><br/>$$\color{#fc6c85}\large{\text{\\#pragma acc parallel seq...}}$$<br/>
    **for each output cell ij2 where ij2_start[ij1] $$\le$$ ij2 $$\le$$ ij2_end[ij1]**
    * get ij2 cell information from output_grid_cell struct
    * if cells meet the overlap criteria 
        * [clip_2dx2d_gpu](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/libfrencutils_acc/create_xgrid_utils_acc.c#L186-L188): get exchange grid cell vertices 
        * [poly_area_gpu](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/libfrencutils_acc/general_utils_acc.c#L295): get exchange grid cell area
        * if the area of the exchange grid cell is larger than [AREA_RATIO_THRESH](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/libfrencutils_acc/parameters.h#L25)
            * store exchange grid cell area: $$\space$$ store_xcell_area[approx_nxcells_b4_ij1+ixcell] = xcell_area  
            * store input parent cell index: $$\space$$ parent_input_index[approx_nxcells_b4_ij1+ixcell]  = ij1
            * store output parent cell idnex: $$\space$$ parent_output_index[approx_nxcells_b4_ij1+ixcell] = ij2
            * ixcell++

return nxgrid;

$${\color{#fc6c85}\large{\<\>\<\>\<\>}}$$

## [Additional information](#additional-information)
The number of exchange grid cells approximated from get_upbound_nxcells_2dx2d_gpu will be an upper bound to the actual number nxgrid.  Get_upbound_nxcells_2dx2d_gpu only checks to see if the input and output grid cells overlap.  It does not check to see if the overlapping area is significant enough and is above the threshold set as AREA_RATIO_THRESH.  Thus not all exchange grid cells counted in upbound_nxgrid_2dx2d_gpu will be considered an exchange in create_xgrid_2dx2d_gpu.          

For the second order conservative method, additional steps to compute the centroid values of the input grid cells and exchange grid cells are required and are not shown in the above outline.

Lastly, exchange grid information are not initially stored in the Interp struct.  Data is temporarily stored in the arrays allocated to be the size of upbound_nxcells and not all array elements hold exchange grid information.  The data needs to be parsed and transferred over to the Interp struct afterwards in the function [copy_data_to_interp_on_device_acc](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/libfrencutils_acc/create_xgrid_utils_acc.c#L791C6-L794)

Diagram illustrating the overlap conditions as done [here](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/libfrencutils_acc/create_xgrid_acc.c#L93-L94)
<p align="center">
<img margin-left="auto" margin-right="auto" src="https://github.com/mlee03/FRE-NCtools/blob/wiki_test/.github/overlap_pic.png">
</p>

Diagram illustrating how the rotate variable is used [here](https://github.com/NOAA-GFDL/FRE-NCtools/blob/main/tools/libfrencutils_acc/create_xgrid_acc.c#L93-L94)
<p align="center">
<img margin-left="auto" margin-right="auto" src="https://github.com/mlee03/FRE-NCtools/blob/wiki_test/.github/rotation_pic.png">
</p>

$${\color{#fc6c85}\large{\<\>\<\>\<\>}}$$