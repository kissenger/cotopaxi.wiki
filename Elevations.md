This article describes the how to obtain elevation data 

## Sources and accuracy of elevation data
### GPS
Vertical accuracy of GPS data is generally considered to be 3 times the horizontal accuracy, and [Garmin](https://support.garmin.com/en-GB/?faq=aZc8RezeAb9LjCDpJplTY7) quote the horizontal accuracy to be "5 to 10 meters (16 to 33 feet) under normal conditions", so we might expect vertical GPS accuracy to be within around 15 to 30m.  However occasionally the user might expect to see [values way outside of reality](http://gpsinformation.net/main/altitude.htm). [Garmin](https://support.garmin.com/en-GB/?faq=QPc5x3ZFUv1QyoxITW2vZ6) themselves state that gps elevation data can be off from map elevations by +/- 400 ft." and to  "Use these values with caution when navigating."<br>
However, it is not the absolute accuracy of the GPS elevation data that is of principal concern to the sports user, but the statistics such as accumulated elevation gain or descent, and these statistics can be strongly affected by the noise inherent in GPS elevation data. [Here](https://www.gpsvisualizer.com/tutorials/elevation_gain.html) is a great article explaining the difficulties in more detail than I have patience for, but what is comes down to is that GPS elevation data is noisy, and unless the data is smoothed or otherwise post-processed, it will greatly overestimate the elevation gain of a given activity.

### Barometric pressure
The best way to measure elevation with a recreational device is to use barometric pressure combined with GPS.  The barometric (or 'baro') data at a given altitude tends to drift slowely over time and this may have a small impact on long activities, but in general will give a good estimation of the cumulative ascent/descent of an activity.<br>
However, Trailscape today only supports route planning rather than activity tracking, and use of barometric pressure derived elevations is therefore not applicable.

### Digital Elevation Models
The third way to get elevation data is to use a Digital ELevation Model - essentially a means to derive an elevation at a given set of coordinates from publically available mapping tiles.  Although this approach is free, it still has some limitations - 1) it depends on the accuracy of the GPS positions; if the coordinates are horizontally out then the returns altitude will also not be accurate 2) the spatial accuracy of the DEM models is limited - the dataset used by Trailscape gives a single elevation values for a 30m x 30m square, and for regions of high gradients this can lead to errors 3) the DEM models can suffer from 'artifacts' depending on the way that the data has been collected - for example radar data can be affected by trees and clouds.<br>

<table>
  <tr>
    <th>Service</th>
    <th>Elevation source</th>
    <th>Useage notes</th>
  </tr>
  <tr>
    <th>[https://blog.racemap.com/tag/elevation-service/](https://blog.racemap.com/tag/elevation-service/)</th>
    <th>[Mapzen](https://github.com/tilezen/joerd/tree/master/docs)</th> tiles, varying accuracy depending on country - seems to be a compilation of data from variety of open source data sources.
  <th>Max request size limited to 10,000 points (POST request), but limits on requests/sec</th>
  <tr>
    <th>Google Maps</th>
    <th></th>
  </tr>
  <tr>
    <th>Mapbox</th>
    <th></th>
  </tr>
  <tr>
    <th>Runalyze</th>
    <th></th>
  </tr>
</table>


### How do Other Platforms Derive Their Elevation Data?
Interestingly there are a variety of methods that I have come across while researching this topic.
<table>
  <tr>
    <th>Platform</th>
    <th>Notes on elevation source</th>
  </tr>
  <tr>
    <th>Strava</th>
    <th></th>
  </tr>
  <tr>
    <th>Google Maps</th>
    <th></th>
  </tr>
  <tr>
    <th>Mapbox</th>
    <th></th>
  </tr>
  <tr>
    <th>Runalyze</th>
    <th></th>
  </tr>
</table>



## Trailscape Elevation Algorithm (upsAndDowns_v1)
### Source data
### Interpolation
### Smoothing

## Trailscape elevations
### Imported Routes
Where a route is imported with elevations, those elevations will be kept.  If the route is long enough to be categorised as 'long' then elevations will not be displayed, nor stats calculated, for the reasons explained below.
If the imported route has no elevations, _or the elevations are incomplete_, then any provided elevations will be discarded and replaced by local elevations algorithm (described below), but only for routes that are not 'long'
### Created Routes
Where a route is created in the trailscape map, elevations are calculated up to the limit of a 'long' route.  Where the route length exceeds this limit, elevations are discarded and the route will be saved without elevations.

## Why are elevations not shown for long routes?
From the discussion in the paragraphs above, we see that elevations derived from Digital Elevation Models are noisy.  They are the next best solution if barometric pressure data is not available, but should only be used as a guide.
For long paths (>1000 points) there are a number of issues that prohibit the calculation of elevations:
* Calculation time becomes very long (this may improve as algorithm improves)
* The summation of the elevation errors introduced by the DEM approach limits useability of the calculated elevation statistics
* Management of the large number of elevation points becomes challenging, particularly when plotting in charts (not insurmountable, but introduces additional calculation overhead for the browser)
Ultimately it comes down to this: elevation data is expensive to calculate and for long paths the accumulated errors limit the value of the data.
## What if elevation data along my long routes is important to me?
We can discuss alternative solutions if this becomes a problem; just raise a feature request.  But in development this approach seems the best.  If its really important now, and a new route can be created over local portions of the longer route, and elevations will be available for this.