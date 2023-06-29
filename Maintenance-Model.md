Because of a lot of mistakes (my own, as well as others), I re-read the documents.

A small note: For convenience, I shorten the term `workOrder` to `Action`, to avoid spelling errors such as replacing `workOrder` with `workorder`, etc.
Note that currently is for internally using only. The user expects to see the term "Work Order".

## Event fields are:

#### Editable fields:

- Name (required)
- Type (required. reference to `EventTypes` table)
- Scheduled date (nullable)
- Comments

#### Auto generated
- Maintainer (reference to `Maintainers` table)
- Status
- Creation Date
- Creator User
- Last Status Change (reference to `EventStatusChanges` table)

#### Notes: 

1. `Scheduled date`: There is no deadline column in events table. The deadline is auto calculated by `Schedule date` + `Evnt.EventType.Deadline`.

2. `Maintainer`: When the user creates the event with Stops, the maintainer set by `Stops.MainteinerId`. If there are stops of more than one maintainer, separated events will be created for each maintainer.

3. When the user wants to add `Actions` to an existing event, he can add only the `Stops` that belonging to the event maintainer.

4. `Status`: The event added to the database with default value: `EventStatus.Draft = 0`.
Change status of the event is a major thing and it saved in `EventStatusChanges` table.

## Action fields are:

#### Setup:
- ActionTypeId (change poster, update flag, fix something, clean, etc. reference to ActionTypes table)
- EventId (nullable. reference to Events table)
- StopId (can be a main stop as well as stubstop)
- RouteId (optional)

#### Stop fields:
- Address
- City
- Lon
- Lat

#### Done:
- Is Done (Boolean)
- Execution Date (null by default. Auto generated value when the maintainer executes the action)
- Execute user (auto generated)

## Action Comments:
Each `action` can contain comments.
The first comment can the user create when he creates the `action`. Additional comments can be added by users.

- ActionId
- User
- CommentDate
- Content

## Action media:
Each `action` can contain media items (pictures, video)
The files are saved in the file system, but there is also a table to manage them.

- ActionId
- User
- Upload date
- Path (local path in the file system)

## Event Status History
- EventId
- Status
- Change Date
- Comments

## Config tables

#### Event types
- Name
- Deadline days (int)
- Extend Deadline (bool. Extends the deadline by 24 hrs for every 50 actions)

#### Action Types
- Name
- Is related to route (Boolean)
- Can open by user (Boolean)

## Enums

#### Event status
- Draft (Value = 0, default value)
- WaitToReview
- WaitToMaintainerData
- Planned
- WaitToAdminData
- WaitToExecApprove
- ExecApproved
- Done
- DoneApproved
- DoneRejected
- Canceled