* Socket Server
  * Reading the whole response is not possible with `readLine()` or `lines()` (Stream)
    * Problem: The request stays open until the response is coming from the server
    * Solution: extract the `Content-Length` and read only char by char!
  * Postman sends 2 requests towards `localhost`. The first one acts like a ping and is cancelled shortly after
    * Problem: The server crashed because of the wrong handling of the client request
    * Solution: Proper Exception handling at every level