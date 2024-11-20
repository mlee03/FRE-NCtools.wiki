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
v_j = \sum_i w_{ij}\space(v_i + \nabla v_i \dot \Delta r_{ij}) 
```
takes into account first order contributions where $$\nabla v_i$$ is the gradient of $$v_i$$ and $$\Delta r_{ij}$$ is the centroid coordinate differences between input cell $$i$$ and exchange cell $$ij$$. Second order remapping takes longer than first order remapping because of the additional centroid-related computations.