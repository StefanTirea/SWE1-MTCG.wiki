## Pitfalls
* Timing issue injecting the User
  * Request & all the values required are converted and injected before the request and filters.
  * Problem: The user gets injected during the PreFilter chain
  * Solution: Put in `null` as a placeholder and after the the PreFilter insert the Authentication Object if available

* Jackson could not find  NonArgConstructor
  * Very strange problem with Jackson & Lombok when using `@Data` and `@Builder` to serialize a Json string
  * Problem: Jackson could find constructor to initialize the object
  * Solution: added configuration in `lombok.conf`

## Others

* Handling Connections
  * I implemented a Connection Pooling system and injecting this into every Repository
  * Connections were set to autocommit off
  * The queries are commited / rollback after the HTTP request
  * Problem: I fetched a new Connection after **every** SQL query => commit / rollback makes only sense with one Connection
  * Solution: Moved the Connection Handling to the HTTP Server `FilterManager` class. For every Http request -> One Connection -> One commit / rollback. Accessing the Connection in the Repository through ThreadLocal.