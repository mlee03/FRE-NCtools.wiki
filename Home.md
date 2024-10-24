# $\color{#fc6c85}\mathrm{fregrid\\_gpu \space temporary \space documentation}$

**fregrid_gpu** a post-processing tool available as part of FRE-NCTools.  It is used to remap data from an input grid to an output grid with capable of offloading compute-intensive procedures to GPU.  Although three remapping schemes are available in the traditional fregrid (bilinear, conservative order 1, and conservative order 2), it has been found that offloading the nearest neighbor search to GPUs was not effective with the current fregrid search algorithm.  Bilinear scheme will be revisited once fregrid is consolidated with horiz_interp and the search algorithm is replaced with that in horiz_interp.  Thus, this report will focus mainly on the conservative methods that are supported by fregrid_gpu.

This wiki contains 
* [exchange grid definition](#exchange-grid)  
* [fregrid_gpu algorithm overview](#fregrid-overview)
* [exchange grid creation algorithm](#exchange-grid-creation) 
* [data interpolation algorithm](#data-interpolation)

## $\color{#fc6c85}\mathrm{exchange \space grid}$
The most computationally intensive part of conservative remapping is creating the exchange grid, i.e, determining which input and output grid cells overlap.  The exchange grid consists of the cells formed from the overlap of the two grids.  
<p align="center">
<img margin-left="auto" margin-right="auto" src="https://github.com/mlee03/FRE-NCtools/blob/wiki_test/.github/exchange_grid_picture.png">
</p>
For example, in the figure above, the black squares are output grid cells.  In the same space is a pink input grid of finer resolution.  The overlapping polygonal regions are exchange grid cells (each colored box is an exchange grid cell).  The output cell data is the sum of weighted data from the overlapping input cells where the weight is the overlapping_area / input_area.
When users specify either first or second order conservative method for remapping, the function setup_conserve_interp_gpu is called first.  In this function, the exchange grid is created and the information is stored in the interp struct.  The remap file is then generated.  The conservation of output grid area - the sum of exchange grid cell area is the sum of  

## $\color{#fc6c85}\mathrm{fregrid\\_gpu \space overview}$

## $\color{#fc6c85}\mathrm{exchange \space grid \space creation}$


## $\color{#fc6c85}\mathrm{data \space interpolation}$

