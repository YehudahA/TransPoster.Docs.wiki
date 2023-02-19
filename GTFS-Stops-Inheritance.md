## GTFS Central Station with Platforms

#### Sample Data

|StopId | StopCode | StopName | StopDesc | Lat | Lon | ParentStation | LocationType
|---|---|---|---|---|---|---|---|
1 | 1231| Flours St. | עיר:עכו רחוב:הפרחים רציף:  קומה: | 32.25 | 34.1 | Null|0
2 | 1232| City Hall | עיר:יפו רחוב:הוורדים רציף:  קומה: | 34.9 | 33.7 | Null|0
3 | 1244| Business Center| עיר:באר שבע רחוב:העצים רציף:  קומה: | 35.5 | 35.21 | Null|0
4 | 3000| Jerusalem Central Station | עיר:ירושלים רחוב:יפו רציף:  קומה: | 32.5 | 35.1 | Null|1
31 | 3000| Jerusalem Central Station | עיר:ירושלים רחוב:יפו רציף:1  קומה: | 32.5 | 35.1 | 4|0
32 | 3000| Jerusalem Central Station | עיר:ירושלים רחוב:יפו רציף:2  קומה: |32.5 | 35.1 | 4|0
33 | 3000| Jerusalem Central Station | עיר:ירושלים רחוב:יפו רציף:3  קומה: |32.5 | 35.1 | 4|0

#### Let's review the table above.

- Stops 1,2,3 are regular stops. Their `ParentStation` is null. `LocationType = 0`.
- Stop 4 is a central station. So `ParentStation` is null. `LocationType = 1`.
- Stop 31,32,33 are child platforms of stop 4. So `ParentStation = 4`, `LocationType = 1`.

Note: Child platofrms shares `StopCode`, `StopName`, `Lat`, `Lon` with their parent.
The platform number of each platform, included in `StopDesc` column after the keyword `רציף`. For example: stop 32 is platform 2.

Note: The GTFS Defines when the bus stops at the platforms. In the `StopId` field of the `StopTimes` table we can find the following values: 1, 2, 3, 31, 32, 33 but not the value 4.

#### Data Normalization

In out GTFS database, we keep the original schema. But in App database, we normalize the data into inheritance.
Let see the Stops.cs diagram.

When we transform the table above into normalized structure, stops 1, 2, 3, 4 are `MainStops`, while `platforms` 31, 32,33 are `SubStops`.