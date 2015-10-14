Welcome to the Extensions-Succession wiki!

First, see the [**Repository Rules**](https://sites.google.com/site/landismodel/developers/developers-blog/repositoryrulesfromthetechnicaladvisorycommittee) from the Technical Advisory Committee.

Ideas/Plan for Century Succession - October 2015

* Need to upgrade libraries to be compatible with new Succession and Cohort libraries. v4.1 

* Eliminate use of ecoregions by:
   - Input soils data via GIS: field capacity, wilting point, percent sand/clay, initial soil C and drainage.  ML: Maps of soil N are not available from SSRGO or STATSGO or any other source I know. You have to use the soil C maps and C/N ratios from the literature to get soil N.   
 -  Modify Climate library to have optional input of separate climate region definition.

* Change maximum ANPP to be a function of solar radiation, LAI, and Light Use Efficiency. ML: This sounds to me like we are shifting Century to be more similar to PnET succession. 

* How to allow max Biomass to vary spatially?  This could also be a spatial input.  Or it could be weighted by maximum ANPP?  ML: might be nice to have both options since the first might be cumbersome.  I also worry that we have that one parameter that adjusts how slowly/quickly max Biomass declines over time and the model is pretty sensitive it it. Optional parameter?  We could suggest ones for different regions- areas where biomass declines slowly as hits max (PNW) or trails off quickly (midwest).

* Make the bio-reductions file necessary only when running extensions when it's needed.

* If you run Century with fire and you don't supply wind speed/ wind direction, then trigger an error.  Right now it runs but produce any fire.

* Add energy budget equations/outputs (to be developed with Jason McLachlan).  