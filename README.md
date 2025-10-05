# Delete All Markers
Plugin for [Autodesk Flame software](http://www.autodesk.com/products/flame).

Delete all timeline or segment markers on the selected clips/timelines.

More convenient than the timeline Gear Menu > Delete All Markers when you have
a large amount of timelines.

## Compatibility
|Script Version|Flame Version|
|---|---|
|v1.X.X|Flame 2022 and up|

## Installation

### Flame 2025 and newer
To make available to all users on the workstation, copy `delete_all_markers.py`
to `/opt/Autodesk/shared/python/`

For specific users, copy `delete_all_markers.py` to the appropriate path below...
|Platform|Path|
|---|---|
|Linux|`/home/<user_name>/flame/python/`|
|Mac|`/Users/<user_name>/Library/Preferences/Autodesk/flame/python/`|

### Flame 2022 up to 2024.X.X
To make available to all users on the workstation, copy `delete_all_markers.py`
to `/opt/Autodesk/shared/python/`

For specific users, copy `delete_all_markers.py` to `/opt/Autodesk/user/<user
name>/python/`

### Last Step
Finally, inside of Flame, go to Flame (fish) menu `->` Python `->` Rescan Python Hooks

## Menus
- Right-click selected items on the Desktop `->` Edit... `->` Delete All Markers
- Right-click selected items on the Media Hub `->` Edit... `->` Delete All Markers
