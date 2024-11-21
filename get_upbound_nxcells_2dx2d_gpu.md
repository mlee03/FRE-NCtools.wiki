## [get_upbound_nxcells_2dx2d_gpu](#get-upbound-nxcells)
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

$${\color{#fc6c85}\large{\<\>\<\>\<\>}}$$

## [create_xgrid_nxcells_2dx2d_gpu](#create-xgrid-nxcells)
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

$${\color{#fc6c85}\large{\<\>\<\>\<\>}}$$

For conservative second order, centroid values for the exchange grid, information to compute the input cell centroid values 
copy only exchange grid data in the temporary arrays to interp struct compute the centroid distance (differences) between input and exchange grid.

$${\color{#fc6c85}\large{\<\>\<\>\<\>}}$$