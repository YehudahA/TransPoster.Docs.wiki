Because of a lot of mistakes (my own, as well as others), I re-read the documents.

A small note: For convenience, I shorten the term `workOrder` to `Action`, to avoid spelling errors such as replacing `workOrder` with `workorder`, etc.
Note that currently is for internally using only. The user expects to see the term "Work Order".

## Event fields are:
- Name
- Type (vandalism, update poster, etc. reference to `EventTypes` table)
- Status
- Scheduled date (nullable)
- Maintainer (reference to `maintainers` table)
- Comments
- Create Date (Auto generated value, without UI)
- Creator (user. Auto generated value, without UI)
- Last Change (reference to `EventStatusChanges` table)

Note: there is no deadline column in events table.
The deadline is auto calculated by `Schedule date` + `Evnt.EventType.Deadline`.

## Action fields are:
- Type (change poster, update flag, fix something, clean, etc. reference to ActionTypes table)
- EventId (nullable. reference to Events table)
- Stop
- Is Done (Boolean)
- Comments (Actually, saved in a separated table. See below)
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
- Can open by user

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
- Cancled