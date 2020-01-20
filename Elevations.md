## Sources and accuracy of elevation data
### GPS
### Barometric pressure
### Digital Elevation Models

## Trailscape elevations
### Imported Routes
Where a route is imported with elevations, those elevations will be kept.  If the route is long enough to be categorised as 'long' then elevations will not be displayed, nor stats calculated, for the reasons explained below.
If the imported route has no elevations, _or the elevations are incomplete_, then any provided elevations will be discarded and replaced by local elevations algorithm (described below), but only for routes that are not 'long'
### Created Routes
Where a route is created in the trailscape map, elevations are calculated up to the limit of a 'long' route.  Where the route length exceeds this limit, elevations are discarded and the route will be saved without elevations.

## Trailscape elevation algorithm (upsAndDowns_v1)
### Source data
### Interpolation
### Smoothing

## Why are elevations not shown for long routes?
From the discussion in the paragraphs above, we see that elevations derived from Digital Elevation Models are noisy.  They are the next best solution if barometric pressure data is not available, but should only be used as a guide.
For long paths (>1000 points) there are a number of issues that prohibit the calculation of elevations:
* Calculation time becomes very long (this may improve as algorithm improves)
* The summation of the elevation errors introduced by the DEM approach limits useability of the calculated elevation statistcis
* Management of the large number of elevation points becomes challenging, particularly when plotting in charts (not insurmountable, but introduces additional calculation overhead for the browser)
Ultimately it comes down to this: elevation data is expensive to calculate and for long paths the accumulated errors limit the value of the data.
## What if elevation data along my long routes is important to me?
We can discuss alternative solutions if this becomes a problem; just raise a feature request.  But in development this approach seems the best.  If its really important now, and a new route can be created over local portions of the longer route, and elevations will be available for this.