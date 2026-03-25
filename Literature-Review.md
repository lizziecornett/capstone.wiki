In 2023, Herguedas-Pinedo et al. made a model that interacts with a simulated set of data for Lake Washington from . The base model models blooms based on bloom density, nutrient density, respiration, photosynthesis, location in the body of water, and flow of water in that location. The set constants in the model are the bloom growth, bloom decline, “percentage of water velocity that is transferred to the HCB”, and weights on respiration and photosynthesis which describe the percentage of respiration and photosynthesis that affect the quantity of nutrients. This base model was then run through Nonlinear Least Squares using the scipy library.

In 2023, Wynne modelled cyanobacteria blooms in Lake Champlain’s Missisquoi Bay using  satellite imagery. Satellite data was run through an algorithm called the Cyanobacteria Index, which sorts pixels from satellite imagery to find cyanobacteria blooms. To develop the model, linear regression between various parameters and cyanobacteria bloom presence was tested. Those results were used to pick 2 parameters for a multiple regression model of yearly cyanobacteria levels: amount of west-to-east atmospheric kinetic energy and the extreme minimum monthly temperature. Wynne also found that phosphorus from river discharge had a lower impact year to year than expected because the sediment cycling of phosphorus already in the lakebed has a much greater impact on the cyanobacteria populations and it operates on a much slower timeframe than river discharge.
The data used and conclusions drawn by Wynne are very impactful, especially since they are on the same body of water (we/I/this author) hopes to model. Wynne’s model, however, is focused on year-to-year changes in frequency of cyanobacteria blooms, while cyanobacteria blooms themselves are specific acute spikes in cyanobacteria populations.

In 2021, Ranjbar et al. published on the feasibility of individual based (also known as agent based) modeling of cyanobacteria blooms. Individual based models can account for bodies of water as three-dimensional spaces with depth more easily than other models.


**Works Cited**

Herguedas-Pinedo, B., Risco-Martín, José L, Esteban, S., López-Orozco, José A, & Besada-Portas, E. (2023). _Predictive modeling and simulation system for the management of harmful cyanobacteria blooms_. 122–133.

Wynne, T. T. (2024). Remote sensing of cyanobacterial blooms in Lake Champlain with a focus on Missisquoi Bay. _Journal of Great Lakes Research_, 50, 2. https://doi.org/10.1016/j.jglr.2024.102293

Ranjbar, M. H., Hamilton, D. P., Amir Etemad-Shahidi, & Helfer, F. (2021). Individual-based modelling of cyanobacteria blooms: Physical and physiological processes. _Science of the Total Environment_, 792, 148418. https://doi.org/10.1016/j.scitotenv.2021.148418



