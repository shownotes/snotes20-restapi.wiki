### Really Realtime
* only internally in the editor

### Kinda realtime
* `Document.latestState`
* synced every X seconds, if there is somebody editing the document
* used by readonly-view (if there is no publication)
* used as backup if the editor acts up
* a new `latestState` overwrites the old one. There is no history. Use Publications for that.

### Publication
* Milestones
* newest publication is shown in archive, older ones via a dropdown-menu
* needs special permission to be **created**
* everybody can **request** one. Requests are added to a internal ToDo-list
