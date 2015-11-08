### `/api/users`
* `/?q=search_query`
  * Supported: `GET` `POST`
* `/:id`
  * Supported: `GET` `PUT` `DELETE`
* `/:id/permissions`
  * see "shared: `permissions`"
* `/login`
  * Supported: `POST`
* `/logout`
  * Supported: `POST`

### `/api/groups`
* `/`
  * Supported: `GET` `POST`
* `/:id`
  * Supported: `GET` `PUT` `DELETE`
* `/:id/permissions`
  * see "shared: `permissions`"

### `/api/podcasts`
* `/`
  * Supported: `GET` `POST`
* `/:id`
  * Supported: `GET` `PUT` `DELETE`

### `/api/episodes`
* `/`
  * Supported: `GET` `POST`
* `/:id`
  * Supported: `GET` `PUT` `DELETE`

### `/api/documents`
* `/`
  * Supported: `GET` `POST`
* `/:id`
  * Supported: `GET` `PUT` `DELETE`
* `/:id/state`
  * see "shared: `documentState`"
* `/?byEpisode=episode_id`
  * Supported: `GET` `POST`
  * same sub-api as `/:id/state`
* `/:id/users`
  * Supported: `GET` `POST` `DELETE`
* `/:id/chatmessages`
  * Supported: `GET` `POST`

### `/api/publications`
* `/`
  * Supported: `GET` `POST`
* `/:id`
  * Supported: `GET` `PUT` `DELETE`
* `/:id/state`
  * see "shared: `documentState`"
* `/request/:documentId`
  * Supported: `GET` `POST` `DELETE`

### `/api/podcasters`
* `/?q=search_query`
  * Supported: `GET`

### `/api/permissionTypes`
* `/`
  * Supported: `GET`

### `/api/statistics`
* `/`
  * Supported: `GET` `POST`
* `/:podcast`
  * Supported: `GET` `PUT` `DELETE`
* `/:podcast/:episode`

### `/api/tags`
* `/`
  * Supported: `GET`

### shared: `permissions`
* `/`
  * Supported: `GET` `PUT`
* `/:type`
  * Supported: `GET` `POST` `DELETE`

### shared: `documentState`
* `/`
  * Supported: `GET`
* `/podcasters`
  * Supported: `GET`
* `/podcasters/:id`
  * Supported: `GET` `POST` `DELETE`
* `/contributors`
  * Supported: `GET` `POST` `DELETE`