Episode numbers change frequently in the real world:
* wrong number when creating the episode
* podcaster changed the episode order
* number not known while shownoting

Which means the episode number cannot be used as an identifier nor can the document name depend on it.

### `Document.name`
* auto-generated 
* primary-key, not changeable
* e.g. `wrint-20130511a`

### `Episode.number`
* user-generated
* normal attribute, changeable
* e.g. `232`

### Resulting URLs
* `/doc/wrint-20130511a`, directly to the document
* `/wrint/232`, **internal** redirect to the document
