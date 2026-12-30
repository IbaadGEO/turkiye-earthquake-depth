# Earthquake depth matters most near the epicentre

**How the choice of earthquake depth changes predicted shaking in Türkiye**

Ibaad Sidik (University of Leicester; University of Cambridge), Alice R. Turner (University of Cambridge) and William Sturgeon (MS Amlin)

Figures from a poster for the COMET Student Meeting, Edinburgh, 11th to 12th of January 2027. The work was carried out during a NERC Research Experience Placement at the Department of Earth Sciences, University of Cambridge, in summer 2026.

## Main results

- Within 25 km of the epicentre, replacing the waveform-modelled depth with a Global CMT or ISC-EHB depth changes peak ground acceleration (PGA) by a median of 27% or 20%.
- At 100 to 200 km, the median change is below 1% for both catalogues.
- For the 2020 Elazığ earthquake, moving the source from 10 to 12 km depth lowers the predicted loss ratio from 31% to 14% at a receiver 5.5 km from the epicentre.

## 1. Why depth matters

<img src="figures/1_geometry.png" width="480" alt="Section through the ground with a shallow and a deep source below one epicentre. The path from the deep source to the receiver is longer.">

Shallow earthquakes shake the ground more than deep ones nearby, because the waves travel a shorter distance. If an earthquake is shallower than its catalogue depth, the predicted shaking is too weak.

<img src="figures/1b_depth_differences.png" width="480" alt="Difference in depth from gWFM for 90 earthquakes. Global CMT is deeper for 68 of 90 and ISC-EHB for 64 of 90.">

Catalogues often disagree on depth. Each dot is one of the 90 earthquakes. The median absolute difference from gWFM is 7 km for both Global CMT and ISC-EHB, and 27 of the 90 differ by more than 10 km in each.

## 2. Methods: same model, different depths

![Map of Türkiye with 311 receivers on a regular grid and 90 earthquakes.](figures/2_map.png)

PGA is calculated with the Akkar et al. (2014) equation at 311 receivers on a 50 km grid, for each of 90 earthquakes with a depth in all three catalogues. PGA is then converted to building loss, the repair cost as a percentage of replacement cost. Each calculation is run with the gWFM (waveform-modelled) depth, then repeated with the Global CMT or ISC-EHB depth, and the results are compared. Only the depth changes between calculations.

## 3. The biggest differences are close to the epicentre

![Bar chart of the median change in PGA by distance. Global CMT: 27, 7, 2 and below 1%. ISC-EHB: 20, 6, 2 and below 1%.](figures/3_pga_change.png)

Median absolute change in PGA relative to the gWFM depth. The 0 to 25 km group contains 27 earthquake–receiver pairs.

## 4. A 2 km difference in depth: Elazığ, 24th of January 2020

![Map of receivers around the Elazığ epicentre, coloured by the fall in loss ratio. The largest falls are within 10 km.](figures/4_elazig.png)

Fall in loss ratio when the source moves from 10 km (USGS) to 12 km (Global CMT) depth. The loss ratio is structural repair cost as a share of replacement cost, for a one-storey unreinforced brick house. This earthquake is separate from the 90 above and uses a 10 km grid.

## Model details

PGA is the median from the Akkar, Sandıkkaya and Bommer (2014) hypocentral-distance model in OpenQuake, with mapped Vs30 (mean shear-wave velocity of the top 30 m) at each receiver. PGA is converted to a loss ratio with one curve from the GEM vulnerability model. gWFM and Global CMT report centroid depths and ISC-EHB reports hypocentre depths. The calculation treats each earthquake as a point source.

## References

Akkar, S., Sandıkkaya, M.A. and Bommer, J.J. (2014) 'Empirical ground-motion models for point- and extended-source crustal earthquake scenarios in Europe and the Middle East', *Bulletin of Earthquake Engineering*, 12(1), pp. 359–387. https://doi.org/10.1007/s10518-013-9461-4

Ekström, G., Nettles, M. and Dziewoński, A.M. (2012) 'The global CMT project 2004–2010: centroid-moment tensors for 13,017 earthquakes', *Physics of the Earth and Planetary Interiors*, 200–201, pp. 1–9. https://doi.org/10.1016/j.pepi.2012.04.002

Nafeh, A.M.B., Aljawhari, K. and Silva, V. (2026) *Global Seismic Vulnerability Model (v2026.0.0)*. Zenodo. https://doi.org/10.5281/zenodo.20730225

Okay, H.B. and Özacar, A.A. (2023) *TRVs30_GeoM - Türkiye Vs30 Model by Geological Engineering Department of METU*. Zenodo. https://doi.org/10.5281/zenodo.10149864

Weston, J., Engdahl, E.R., Harris, J., Di Giacomo, D. and Storchak, D.A. (2018) 'ISC-EHB: reconstruction of a robust earthquake data set', *Geophysical Journal International*, 214(1), pp. 474–484. https://doi.org/10.1093/gji/ggy155

Wimpenny, S. and Watson, C.S. (2021) 'gWFM: a global catalog of moderate-magnitude earthquakes studied using teleseismic body waves', *Seismological Research Letters*, 92(1), pp. 212–226. https://doi.org/10.1785/0220200218

## Notices

This repository contains figures only. The country outline is from Natural Earth. The loss results use the GEM vulnerability model, licensed under CC BY-NC-SA 4.0.
