In order for things to be consistent, I propose we adopt a standard lexicon for certain things like properties, fields, and credentials.

When possible, let's rely on TinkerPop definitions, since they are more standard.

It is also worth noting that the `Commands\Builder` is modeled after OrientDb's SQL.

* **properties**: individual fields from a record like a `User`'s username, birthday, and age.
* **metaProperties**: record properties about the record itself (label, cluster, etc)
* **label**: The type of record (analagous to table in SQL). Class in OrientDB.
* **config**: Configuration for any object. Uses especially in the driver. What the driver needs to connect and execute against a datastore. Could include hostname, url, username, etc. Specific to driver. Both required and optional properties.
* **vertex**: A single node record in a graph
* **edge**: a relationship record in a graph
* **`Response`**: a data transport object that holds properties for a single edge or vertex. Is not aware of context. Does not connect back to driver. Just a result.
* **`Command`** not be aware of the context (not aware of either the driver or the connection) It's just a language building tool. `Command::getScript('language')` provided the proper CommandProcessor exists for that language.
* **`Query`** is aware of context and uses (potentially wraps) `Command`
Query can have a reference to a `Model` as part of it's "context". If it does it will delegate Object mapping to that Model and return the result instead of returning a generic Collection returned by the Driver
* **`Driver`s** are responsible for mapping results to a consistent format. They provide several mapping methods that the Query can use depending on the user's expected result set (Query::all(), Query::one(), Query::tree() etc..)
* **`Model`** is aware of the context and is a direct correlation to a __label__, connection/driver/etc.
