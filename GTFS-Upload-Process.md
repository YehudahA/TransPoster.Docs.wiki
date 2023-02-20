In GTFS database, there are 3 sets of same tables, separated by schema:

1. `curr` stores the most updated data.
2. `prev` stores the previous data.
3. `load` stores temporary the uploaded data, until it finished.

Every midnight, the app will update the tables. The new data will be uploaded into `load` schema.
When update will be finished, tables will be rotated.

`load` will become `curr`, `curr` will become `prev`. finaly, the old `prev` will empty and become `load`, ready to the next upload.

`load` >> `curr` >> `prev` >> `load`.

Each update is documented in `dbo.Updates` table.