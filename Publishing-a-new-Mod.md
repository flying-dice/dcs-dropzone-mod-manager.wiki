To publish a new mod you must first create the mod in the database and assign a maintainer.

Mods can currently only be created with direct database access to avoid spamming.

Once a user completes the request form, either manually (via https://github.com/flying-dice/dcs-dropzone-mod-manager/issues/new?template=request-mod-listing.md) or via dropzone a new issue is created.

Use the following template to create an initial mod in the database:

```json
{
  "id": "ID",
  "homepage": "HOMEPAGE",
  "name": "NAME",
  "description": "DESCRIPTION",
  "authors": [],
  "tags": [],
  "category": "",
  "license": "",
  "latest": "",
  "versions": [],
  "imageUrl": "",
  "content": "QWRkIGEgZ29vZCByZWFkbWUgc28gdXNlcnMgY2FuIHVuZGVyc3RhbmQgeW91ciBtb2QuLi4=",
  "maintainers": [],
  "deleted": false
}
```