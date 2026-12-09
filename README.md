# Boba Gentrification in Flushing, Queens, NY
*Created by Clara Lee, for the course Command-Line GIS (Fall 2026).*

##Data and approach
This project looks at the correlation between the presence of boba shops and 

## Concentration of Asian Population in Flushing, Queens Over Time 
This is the first static map I created, depicting the shift in concentration of the Asian population in Flushing at the block group level over time! 

![Static map comparing the concentration of Asian population in Flushing at the block group level from 2014 to 2024](asian_pop_flushing.png)

## Interactive Map

This is the interactive map I created, complete with a heat map, custom icons to denote the location of each boba shop, and more! 

<iframe src="flushing_boba_webmap_draft.html" height="855" width="100%"></iframe>

You can explore this map in more depth [as its own web page here.](flushing_boba_webmap_draft.html)

### Data sources:
1. Dataset of all boba shops in Flushing, Queens created and refined by author using a Yelp API. The format was originally a CSV file, but it was geoprocessed into a geodataframe with boba shops that were located only in Flushing. 
2. Flushing block group boundaries: NJGIN, 2024. Had to filter to just the desired block groups in Flushing, Queens.
3. ACS 2024 5-year estimate of Table B02001 Race. This was used to calculate the percentage of Asian population in each block group.
