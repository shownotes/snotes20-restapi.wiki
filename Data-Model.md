# Database Model

## Geplant
![Geplant](http://i.imgur.com/l6epKow.png)

## Aktuelle Unsetzung
![Aktueller Stand](http://file.fastreboot.de/snotes20_db.svg)

### ToDo
* when did a user open/edit a document?
* (podcaster vs. user)
* user <=> note
* requesting podcasts, episodes
* aliases for podcast slug
* regular episodes

### Changelog

#### 1.3
* + Sendung.canceled

#### 1.4
* Snapshots<=>content aufgelöst. Bei einem latestContent sind creator, preliminary und comment null.

#### 1.5
* too much. (mumble)

#### 1.6 
* Document <=> Group hinzu
* User Info (twitter, etc) hinzu
* snapshot <=> content gelöst
* +PublicationRequest.state
* +Podcast.infotext
* +Document.accessDate
* ~Document.changeDate nullable
* +PermissionType.dataType

#### 1.7
* +episode.image
* +podcast.image
* +episode.changedFields
* +podcast.changedFields
* +episode.deleted
* +podcast.deleted
* PublicationRequest.user => requester
* PublicationRequest depends on Episode, not Document

#### 1.8
* nothing yet