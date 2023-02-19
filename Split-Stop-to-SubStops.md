Sometimes, a station becomes too crowded because too many routes pass through it. There is no room for all the people to wait at the same stop.

The solution is split the stop to sub stops (typically sheds, but not always). several stops are installed, side by side and each route stops at a specific sub stops.

Separate posters are produced for each sub stop.

This scenario is similar to a central station that has platforms. But there is a very important difference: a central station, managed by GTFS. We get From the GTFS all the information about the platforms and the routes passing through them.

But in this case, we need to manage the substops ourself, and we need to manually associate the routes to sub stops. The GTFS only tells us that the route passes through the parent stop, and we need to define which subsstop the line passes through.

**The management of the split stops is one of the main functions of the application.**


### Split Process

In Stops/Details, the user clicks on **Split **button. Then, these changes occur:
1. Two SubStops added. Each SubStop has a name derived from the name of the parent stop plus a running number.
2. If properties `StructureType` and `PosterType` are set to the parent Stop, they copied to `SubStops`, and the fields of the `Stop` will change to `null`.
3. `Stop.IsGtfsStop = false;` (To differentiate between the original stops of the GTFS and the artificial stations we add).
4. `Stop.Status = StopStatus.NeedUpdate;` (Because the user has to associate routes to SubStops)

The user can add, edit or remove SubStops.

After the user associate all routes to SubStops, then `Stop.Status = StopStatus.Updated;`.

If new route added to the Stop by GTFS, the `GtfsUpdate` service change to status to `NeedUpdate`;