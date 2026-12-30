# LA Access Atlas

DSCI 554 team project exploring two questions for Los Angeles. How does modeled travel to public libraries change with time of day and travel assumptions? Where do higher FEMA hazard scores coincide with higher shares of households without a vehicle?

## Results at a glance

| View | What to look for |
| --- | --- |
| Library access | Select Central Library to see its modeled catchment. Switch travel mode or select an hour in the D3 matrix to update the map. The project modeled access to **73 libraries** and computed **1,233** nearest-library routes in the walking baseline. |
| Risk and vehicle access | Use the bivariate map and linked scatterplot to see where the two measures overlap across **1,271** city-intersecting census tracts. |

![LA Access Atlas showing the modeled Central Library catchment](library-catchment.jpg)

[Open the interactive demo](https://dsci-554.github.io/project-20263-team-3/)

The coverage counts refer to representative tract points. Traffic and heat settings are model scenarios. Actual library availability and street-level evacuation safety fall outside the analysis.

## My contribution

I integrated the choropleth, route layers, and linked charts, connected the weather and traffic controls and the hourly matrix to map updates, and checked responsive layouts and interaction consistency. I also documented visual encodings and linked interactions in the paper and aligned figures and captions with the demo.

**Stack** · React, TypeScript, D3, deck.gl, MapLibre
