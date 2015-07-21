In order for things to be consistent, I propose we adopt a standard lexicon for certain things like properties, fields, and credentials.

When possible, let's rely on TinkerPop definitions, since they are more standard.

It is also worth noting that the `Commands\Builder` is modeled after OrientDb's SQL.

* **properties**: individual fields from a record like a `User`'s username, birthday, and age.
* **metaProperties**: record properties about the record itself (label, cluster, etc)
* **label**: The type of record (analagous to table in SQL). Class in OrientDB.
* **credentials**: Configuration the driver needs to connect and execute against a datastore. Could include hostname, url, username, etc. Specific to driver. Both required and optional properties.
* **vertex**: A single node record in a graph
* **edge**: a relationship record in a graph
