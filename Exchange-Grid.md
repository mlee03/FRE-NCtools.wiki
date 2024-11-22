## [Exchange grid definition](#exchange-grid-definition)
The most computationally intensive component of conservative remapping is the exchange grid creation.  The exchange grid consists of cells formed from the overlap between the input (source) and output (target) grid.  
<p align="center">
<img margin-left="auto" margin-right="auto" src="https://github.com/mlee03/FRE-NCtools/blob/wiki_test/.github/exchange_grid_picture.png">
</p>
In the figure above where the black squares are the output grid cells and the pink squares are the input grid cells, the colored polygons formed by the overlapping input and output grid cells are the exchange grid cells.  Fregrid_gpu, as with fregrid, works with exchange grid cells that have up to 8 vertices and can handle commonly used grids such at cubed-sphere, latxlon, and tripolar.

$${\color{#fc6c85}\large{\<\>\<\>\<\>}}$$

## [Remapping](#remapping)
For first order conservative methods, data is remapped to the output grid by 
```math
v_j = \sum_i w_{ij} v_i
```
where $$v_j$$ is the data value for output cell $$j$$, $$v_i$$ is the data value for input cell $$i$$, and $$w_{ij}$$ is the remapping weight between input cell $$i$$ and output cell $$j$$.  Remapped data to the output grid is the weighted sum over all input cell data for input cells that overlap with cell $$j$$.  The weights $$w_{ij}$$ represent the fractional contribution of $$v_i$$ to $$v_j$$ and is given by $$w_{ij} = A_{ij}/A_i$$, where $$A_{ij}$$ is the exchange grid cell area and $A_i$ is the input cell area.  Weights for non-overlapping input cells with cell $$j$$ will be zero.  

The second order remapping scheme 
```math
v_j = \sum_i w_{ij}\space(v_i + \nabla v_i \dot dr_{ij}) 
```
takes into account the first order term in the series expansion where $$\nabla v_i$$ is the gradient of $$v_i$$ and $$dr_{ij}$$ is the centroid coordinate difference between input cell $$i$$ and exchange cell $$ij$$. Second order remapping takes longer than first order remapping because of the additional computations required for the centroids.

$${\color{#fc6c85}\large{\<\>\<\>\<\>}}$$


## [Additional resources](#additional-resources)
* [Jones, P.W.: First- and Second-Order Conservative Remapping Schemes for Grids in Spherical Coordinates, _Mon. Wea. Rev._, **127**, 2204-2210](https://journals.ametsoc.org/view/journals/mwre/127/9/1520-0493_1999_127_2204_fasocr_2.0.co_2.xml)

* [Taylor, K. E.: Truly conserving with conservative remapping methods, _Geosci. Model Dev._, **17**, 415–430](https://gmd.copernicus.org/articles/17/415/2024/)

$${\color{#fc6c85}\large{\<\>\<\>\<\>}}$$
