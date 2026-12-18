---
title: "Glacier meltwater and high Andean wetlands"
excerpt: "MSc by Research, University of Sheffield (2024–2025). Modelling glacier meltwater in a small catchment of the Cordillera Blanca, Peru, and its relationship with the health of high-altitude wetlands (bofedales)."
collection: portfolio
---

*MSc by Research project, University of Sheffield, 2024–2025. Supervisor: Dr Robert Bryant.*

Bofedales are high-altitude wetlands in the Andes that are fed partly by glacier meltwater. In my MSc project I looked at how meltwater from a small glacierised catchment in the Cordillera Blanca, Peru, has changed since 1970, and whether those changes show up in the health of the wetlands below.

What I did
------
- Coupled the COSIPY surface energy and mass balance model with the Open Global Glacier Model (OGGM), so that modelled melt took account of ice flow and glacier retreat rather than treating the glacier as static.
- Forced the model with bias-corrected WRF regional climate model output and ERA5 reanalysis, and compared the forcing data with automatic weather station records.
- Built a 1970 digital elevation model from historical aerial photographs using structure-from-motion, and used historical elevation data shared by Dr Racoviteanu (Université Grenoble Alpes).
- Scored wetland health from cloud-free Sentinel-2 and Planet Labs imagery between 2015 and 2025. The Planet Labs data were provided through a data access grant.
- Ran the model on the University of Sheffield's high-performance computing cluster.

What I found
------
- Modelled meltwater runoff from the catchment increased between 1970 and 2005.
- Wetland health tended to improve with increased melt, but not with high water levels alone.
- Existing ice thickness estimates for these glaciers appear to be unreliable: modelled ice thickness was underestimated compared with the historical data.

Code
------
The coupled model set-up is on GitHub at [hazebam/cosipyxoggm](https://github.com/hazebam/cosipyxoggm). Since finishing the project I have contributed some of this code back to the open-source [COSIPY](https://github.com/cryotools/cosipy) model.
