## What is a Route and a Trail

### Routes
A route is a collection of points defining the path the user intends to take for a future activity.  It may contain elevations, but will not contain activity recorded parameters such as cadence, heart-rate etc.  If you import an activity as a route (ie, you launch "Import Route" but select a track file) all user data will be discarded and the remaining data treated as a route, including categorisation as a 'long' route, elevations logic and simplification, all of which are described further in this page.

### Tracks
A track is a collection of points accompanied by recorded parameters describing a users activity. When a track is imported it is important that no user data is lost, so there is no simplification and no stripping of elevations.  However, it is not the purpose of Trailscape to store users original data, so although you can export your files in both .gpx and .fit (in the future) format, it is likely that the output will differ from the original and this includes possible loss of parameters not integral to the Trailscape experience.

### Paths
Paths is the term used by Trailscape to describe both routes and tracks.

## Statistics and Info
### Routes
* Distance
* Number of points
* Simplification ratio 
* Direction (cw or ccw)
* Category (one-way, loop, out-and-back)
* Elevations
### Trails

## Automatic naming of routes
If a name is not supplied, the name shown is a concatenation of the path Category and it's type, eg "One Way Route", or "Out-and-back Track".

## How are Routes treated?

## Auto-simplification
Imported routes are simplified using ########## algorithm.  Routes created in Trailscape are also simplified (snap to road/path coordinates returned by the mapping API are simplified before being displayed on the map, and the resulting path further simplified when it is sent to the back-end. The reason for this is that one purpose of Trailscape is to allow the manipulation of long-distance routes, and by enforcing simplification we ensure that the amount of data remains manageable.  A particular problem is the latency involved in gathering elevation data for a given set of coordinates, and this problem is also improved when we minimise the number of points in a route (and further managed for long routes by neglecting elevations, as described in ####).

## Elevations

## Direction Algorithm

## Categorisation Algorithm

## Exporting a route