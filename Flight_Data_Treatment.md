# Repeated Data Points
As mentioned in the [Caveats of Basic Open Sky Data Query](https://github.com/Flight-Path-Analysis/FlightPathAnalysis/wiki/Basic_OpenSky_Data_Query#:~:text=76.2%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7C%20false%20%20%20%20%7C%201688173200%20%7C%0A...-,Caveats,-It%20seems%20that), the data from OpenSky is filled with the previous value if not available for a given seconds
![image](https://github.com/Flight-Path-Analysis/FlightPathAnalysis/assets/29161499/802fbb96-01e5-4ef8-a202-e375bf5da2b5)
One treatment of the data that is done is to simply go over values of `lat` and `lon`, and if there's a repeat, simply delete that data point, which will yield more accurate interpolations in the future.

# Starts Late / Ends Early

When attempting to categorize different flight paths, tSNE constantly revealed two clusters separate from the rest, as can be seen below
<img width="924" alt="image" src="https://github.com/Flight-Path-Analysis/FlightPathAnalysis/assets/29161499/f1b794ce-cd5c-488c-8bf6-aa927f57466b">
Looking at flight paths corresponding to those clusters revealed that they were flights that, more often then not, "started late" or "ended early", as can be seen below on the plots for Cluster 2 and Cluster 3.
![image](https://github.com/Flight-Path-Analysis/FlightPathAnalysis/assets/29161499/04b33802-873f-4dbb-9fe4-c1cad3054a1f)
To address this issue, the `coordinate-distance-thresh` attribute was added to the `config.yml` in order to set a minimum threshold for the starting airport. This is further evident when looking at distributions of starting and ending longitudes and latitudes for the clusters
![image](https://github.com/Flight-Path-Analysis/FlightPathAnalysis/assets/29161499/cf9d24f2-0c1d-491d-8725-84e6732224be)
A good value for it can be inferred from the table below, showing the standard deviation of starting and ending longitude and latitude for the clusters.
<img width="730" alt="image" src="https://github.com/Flight-Path-Analysis/FlightPathAnalysis/assets/29161499/ec3f077d-8e2e-4d50-9a38-aee3dcdea331">
A threshold of ~$3\sigma$ of the valid clusters (not 2 and 3) should suffice for most cases. So a default value of `coordinate-distance-thresh = 0.12` should work out well. That is, if the flight had a latitude or longitude greater than that value from the airport's nominal coordinates, it's valid.
