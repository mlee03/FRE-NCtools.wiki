# $\color{#fc6c85}\mathrm{fregrid\\_gpu \space temporary \space documentation}$

**fregrid_gpu** a post-processing tool available as part of FRE-NCTools.  It is used to remap data from an input grid to an output grid with capable of offloading compute-intensive procedures to GPU.  Although three remapping schemes are available in the traditional fregrid (bilinear, conservative order 1, and conservative order 2), it has been found that offloading the nearest neighbor search to GPUs was not effective with the current fregrid search algorithm.  Bilinear scheme will be revisited once fregrid is consolidated with horiz_interp and the search algorithm is replaced with that in horiz_interp.  Thus, this report will focus mainly on the conservative methods that are supported by fregrid_gpu.

This wiki contains 
* [exchange grid definition](#exchange-grid)  
* [fregrid_gpu algorithm overview](#fregrid-overview)
* [exchange grid creation algorithm](#exchange-grid-creation) 
* [data interpolation algorithm](#data-interpolation)

### $\color{#fc6c85}\mathrm{exchange \space grid}$
![test test test](https://github.com/mlee03/FRE-NCtools/blob/wiki_test/.github/exchange_grid_picture.png)


### $\color{#fc6c85}\mathrm{fregrid\\_gpu \space overview}$

### $\color{#fc6c85}\mathrm{exchange \space grid \space creation}$

### $\color{#fc6c85}\mathrm{data \space interpolation}$

