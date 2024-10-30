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
v_j = \sum_i w_{ij}\space(v_i + \nabla v_i \dot \Delta r_{i}^{ij}) 
```
takes into account first order contributions where $$\nabla v_i$$ is the gradient of $$v_i$$ and $$\Delta r_{i}^{ij}$$ is the centroid coordinate differences between input cell $$i$$ and exchange grid cell $$ij$$.  Second order remapping takes longer than first order remapping because of the additional centroid-related computations.

## $\color{#fc6c85}\mathrm{fregrid\\_gpu \space overview}$




## $\color{#fc6c85}\mathrm{exchange \space grid \space creation}$


## $\color{#fc6c85}\mathrm{data \space interpolation}$

