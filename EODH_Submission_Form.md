---
participant_full_name: "Gijs van den Dool"
email_address: gijs.vandendool@gmail.com
notebook_authors: [
    "Gijs van den Dool"
]
notebook_title: "Feeling the Neighbourhood: Spatial 3-30-300 Supply vs 30-Minute Nature Immersion"
coding_language_used: "Python"
makes_use_of_eodh_data: true
runs_on_eodh_jupyter_environment: true
data_sources_used: ["Sentinel-2"]
all_declarations_affirmed: true
---

# Submission

## Abstract (100 words)
How does an urban neighbourhood feel to live in and walk through? This notebook operationalises urban sensory comfort across a 45-minute pedestrian walkscape at Uber H3 Resolution 10 (~1.4 ha) by combining Cecil Konijnendijk's 3-30-300 spatial supply rule (Axis A) with a behavioural 30-minute nature immersion metric adapted from the Finnish 3x30=300 guideline (Axis B). Using Sentinel-2 summer NDVI from the EO Data Hub, 1 m canopy height, and full OpenStreetMap road/park networks, it classifies blocks into a 3x3 bivariate matrix—distinguishing Effortless Calm from Fragmented Green, Gateway Blocks, and Sensory Deficit.

## AI Disclosure: Describe how you used AI in authoring this notebook (100 words)
AI coding assistants were used to structure and harden the Python notebook for reproducible execution, implement retry/caching guards for OpenStreetMap Overpass queries, abstract Sentinel-2 data acquisition across EODH (`pyeodh`) and local (`ee`) environments, and refine matplotlib cartographic layouts. All conceptual frameworks, spatial thresholds, dataset selections, and analytical interpretations were designed, verified, and validated by the author.

## References: Provide the URLs of any code sources that you used in authoring this notebook (optional)
- https://github.com/GvdDool/GvdDool.github.io/blob/main/projects/30dayMapChallenge-2026/day-28/README.md
- https://github.com/EO-DataHub/eodh-community-notebook-competition

## Commercial Data: Potential for Future Inclusion of Commercial Data: How could your notebook make use of the commercial datasets on the EODH and how would you adapt the notebook to do this? Not requiring commercial data is a valid response. (100 words)
This workflow could integrate very high-resolution commercial optical imagery (e.g. Airbus Pléiades or PlanetScope) or commercial LiDAR/DSM products available via the EODH to replace the 1 m global canopy height proxy with city-specific, up-to-date 3D crown volume and street-canyon shade models. Adapting the notebook only requires updating the raster ingestion step to read the commercial STAC asset from EODH into the standardised 10 m UTM canopy grid.

## Declarations
By submitting this notebook:
- I/we agree to abide by the competition rules.
- I/we confirm this submission is my/our own original work.
- I/we grant the Earth Observation Data Hub a non-exclusive license to use, reproduce, modify, and display my/our work for promotional and educational purposes, including featuring it in the EODH Processes Catalogue and Documentation Site.
- I/we confirm that the code submitted may be published under the MIT license.
- I/we agree for the provided email address to be shared with the prize awarding organisations in the case that my/our notebook is a winning selection.

## Additional Notes (optional)
- The notebook includes a `RUN_ENV` switch (`"AUTO"`, `"EODH"`, `"LOCAL"`) so Sentinel-2 data is fetched via `pyeodh` when running on the EO Data Hub Jupyter environment and via Google Earth Engine when running locally.
