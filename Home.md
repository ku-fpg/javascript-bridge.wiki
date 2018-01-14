Welcome to the javascript-bridge wiki!

JavaScript Bridge is an easy way of calling JavaScript from Haskell,
using web-sockets as the underlying transport mechanism.

JavaScript Bridge is for running JavaScript *fragments*. The basic
method is `sendCommand`, which sends a `Text` based `Command`
to the JavaScript.

```Haskell
sendCommand :: Engine -> Command -> IO ()
```






