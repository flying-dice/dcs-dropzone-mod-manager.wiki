To publish a new mod you must first create the mod in the database and assign a maintainer.

Mods can currently only be created with direct database access to avoid spamming.

Once a user completes the request form, either manually (via https://github.com/flying-dice/dcs-dropzone-mod-manager/issues/new?template=request-mod-listing.md) or via dropzone a new issue is created.

Use the following template to create an initial mod, update each field and ensure the maintainer is correct.

An API Key is needed for this operation so only admins can perform this operation.

**Avoid committing directly to the DB as it can cause issues if a field is not in the expected format.**

```shell
curl --location 'http://localhost:8000/user-mods/' \
--header 'accept: application/json' \
--header 'x-api-key: abc123' \
--header 'Content-Type: application/json' \
--data '{
  "id": "hello-world-2",
  "homepage": "https://github.com/flying-dice/hello-world-mod",
  "name": "Hello World",
  "description": "My Simple Description",
  "authors": [],
  "maintainers": ["16135506"]
}'
```

> This is hopefully only a temporary measure but also looking to avoid lots of re-posting from DCS User files etc with low quality.