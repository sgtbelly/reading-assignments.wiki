* WHAT
  -  So you need to make your app respond to events from the server. Usually, this is referred to as real-time, meaning you aren’t going to rely purely on the client to decide when to get data from the server, instead the server will stream data down to the client as it becomes available. Data gets pushed to the client from the server, instead of being pulled from the client.

* HOW
  -  Websockets are long-running duplex channels between the client and server. So the most important thing to do on the server is to handle a connection of a client so that you can publish (emit) events to that client. 

* WHY
  -  I think it’s safe to assume that you are reading this post because you are interested in seeing how to combine sockets and React to make your app more real-time.