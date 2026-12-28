# functions.lua

`shared/functions.lua` contains helper functions for radiology. There are no settings here, and most servers should leave this file as it is.

| Function | What it does |
| --- | --- |
| `RadiologyPickModality(findingCategory)` | Picks a scan type from `Config.Radiology.CategoryModality`. |
| `RadiologyNeedsImaging(callType)` | Checks whether a call type needs imaging. |
| `RadiologyGetRoomTypeInfo(roomType)` | Returns the defaults for a room type. |
| `RadiologyForEachRoom(callback)` | Loops over every hospital room. |
| `RadiologyGetRooms(filter)` | Returns hospital rooms, optionally filtered by `roomType`, `job` or `stationName`. |
| `RadiologyApplyCoordOverrides(overrides)` | Applies saved room coordinates. |
| `RadiologySetRoomCoords(roomId, coords)` | Updates the coordinates of one room. |
