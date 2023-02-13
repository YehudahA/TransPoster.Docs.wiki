This article explains the `AppStops` table and life cycle of the stops.


### New stop added

At 20/01/2023, MOT added a new stop to GTFS database.
Our `GtfsUpdate` service (development in progress) detect that new stop added, and copy it to `AppStop` table.

Now, the stop state is:
`IsActive = true;`
`Status = StopStatus.New;`

The user can not produce posters to this stop, because the leak of mandatory data.
In Stops/Index, the user alerted about it.

![image](https://user-images.githubusercontent.com/12732432/218423831-5bd93acf-cc5d-4b1a-a202-f4909940dac7.png)


#### Mandatory fields
- `OperatorId`
- `MaintainerId`
- `SecondaryLang`
- `StructureType`
- `PosterType`


### Stop Update

At 22/01/2023, the user updated the mandatory data, through Stops/Details of through bulk insert.

Now, `Stop.Status = StopStatus.Updated` and we can produce a poster.


### Need update

In future, the user can split the stop to `SubStops`. Then he should also to associate the routes with SubStops. Until the user complete to accossiate, `Stop.Status = StopStatus.NeedUpdate`.


### Stop Deleted

At 20/01/2024, MOT removed the stop drom GTFS database.
Our `GtfsUpdate` service detect that the stop removed, and change the `AppStop` table.

Now, the stop state is:
`IsActive = false;`
`status = null;`