## Pitfalls
* Timing issue injecting the User
  * Request & all the values required are converted and injected before the request and filters.
  * Problem: The user gets injected during the PreFilter chain
  * Solution: Put in `null` as a placeholder and after the the PreFilter insert the Authentication Object if available

## Others