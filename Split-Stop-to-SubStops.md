Sometimes, a station becomes too crowded because too many routes pass through it. There is no room for all the people to wait at the same stop.

The solution is split the stop to sub stops (typically sheds, but not always). several stops are installed, side by side and each route stops at a specific sub stops.

Separate posters are produced for each shed.

The information which route stops at each SubStop is not managed by `GTFS` and our application needs to manage it.

**It is one of the main functions of the app.**


### Split Process

In Stops/Details, the user clicks on **Split **button. Then, these changes occur:
1. Two SubStops added. Each SubStop has a name derived from the name of the parent stop plus a running number.
2. If properties `StructureType` and `PosterType` are set to the parent Stop, they copied to `SubStops`, and the fields of the `Stop` will change to `null`.
3. `Stop.HasSubStops = true;`
4. `Stop.Status = StopStatus.NeedUpdate;`

The user can add, edit or remove SubStops.

After the user associate all routes to SubStops, then `Stop.Status = StopStatus.Updated;`.

If new route added to the Stop by GTFS, the `GtfsUpdate` service change to status to `NeedUpdate`;