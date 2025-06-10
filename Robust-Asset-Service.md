The index of this documentation is at [[Iains Documentation Skunkworks]].

> **Work In Progress**: This is officially a draft, based on a reading of the source code that is referenced during the boot up and initialization of the Robust server.
>
> Still to be documented is the XML serializations for the HTTP endpoints.

This page refers to the Asset Service which is instantiated by the AssetServiceConnector from the Robust.ini configuration.

## HTTP endpoints (on the Robust private port)

### GET `/assets`

There are three commands associated with this endpoint:

* `/assets/{id}/data` where {id} is replaced with the asset UUID
  * Returns the asset binary data. The Content-Type header is set to "application/octet-stream"
  * If not found, 404.
* `/assets/{id}/metadata` where {id} is replaced with the asset UUID
  * Returns an XML stream of the asset's metadata, an `AssetMetadata` object.
  * The Content-Type header is set to (strangely) a type appropriate to the binary data, even though this response is XML.
  * If not found, 404.
* `/assets/{id}` where {id} is replaced with the asset UUID
  * Returns an XML stream of the entire asset, metadata plus binary asset data, the `AssetBase` object.
  * If not found, 404.
* Any other form of path gets a 400.

### POST `/assets`

Create a new asset or update an existing asset. The request body is expected to be an XML serialization of the asset, metadata and asset data.

If the post body does not de-serialize into a valid `AssetBase` object, a 400 error is returned.

* `/assets` with no parameters
  * Creates a new asset. Returns an XML serialization of the UUID of the new asset.
* `/assets/{id}` where {id} is the UUID of an existing asset.
  * Updates the asset.
  * Returns an XML serialization of a boolean, true for success, false for failure.
  * In Robust, this is a no-op. Nothing happens and it always returns false.

### DELETE `/assets`

Delete an asset. Depends on the AllowRemoteDeleteXXX properties in the `[AssetService]` section.

* `/assets/{id}` where {id} is the UUID of the asset to delete.
  * Attempts to delete the asset, if it is allowed by the configuration.
  * Returns an XML serialization of a boolean. If the asset was deleted, it returns true, else returns false.

### POST `/get_assets_exist`

Check to see if the given assets exist.

* The request body is an XML serialization of an array of strings. Each string is a UUID of an asset.
* The response body is an XML serialization of an array of booleans. Each one indicates whether the corresponding UUID exists in the asset database.

## XML Serializations

To be documented. Two classes: `AssetBase` and `AssetMetadata`.

## Default Asset Set

The "Library" folder of the avatar's inventory is filled with default assets. These can be loaded into the asset storage during server boot from the filesystem. Note that it is not necessary to load them every boot, once they have been loaded into the database (or the FSAsset store directories).

The root of the default assets is in a Nini XML configuration file. The location of this file is specified in the `AssetService|AssetLoaderArgs` property in the server configuration. In an unmodified build, it can be found in the `assets/AssetSets.xml` file. The `AssetService|AssetLoaderEnabled` property controls whether loading is done or not.

### The Asset Sets Root

The root configuration has a section for each asset set. The section name is ignored.

Each section has one property, called `file`. This is the filename of a Nini XML configuration file. It is relative to the directory this asset sets root XML file is in, **not the pwd**!

### The Asset Sets

In an unmodified build, each asset set is in a subdirectory of the directory the root XML file is in. The asset set is described in a Nini XML configuration file.

Each asset has its own section. The section name is ignored.
* `assetID` (string) The UUID for the asset. If omitted, a random UUID is assigned.
* `name` (string) The asset name. Defaults to the empty string.
* `assetType` (number) The asset type. Defaults to 0 (texture).
* `description` (string) The asset description. This is ignored, and not actually stored in the database / asset store.
* `fileName` (string) The data file containing the asset. This is relative to this asset set XML file, **not the pwd**!
  * If this is omitted, then the asset is stored without a data file. Some asset types may not require a data file?

**NOTE**: The defaults above are not particularly useful, so if you are creating new assets, it would behoove you to explicitly specify them all.

### Boot Time Loading

If default asset loading is set up and enabled, they are loaded from the filesystem into the asset store.

For each individual asset, if it has the same UUID as one already in the store, the data blobs are compared. If they have the same hash, nothing happens. If the hashes differ, the asset in the filesystem is considered to be an update and the asset in the store is replaced.

If the UUID is not found in the store, this asset is considered new and added to the store.
