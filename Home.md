**JavaScript Bridge** is an easy way of calling JavaScript from Haskell,
using web-sockets as the underlying transport mechanism.

JavaScript Bridge runs JavaScript *fragments*. The basic
Haskell method is `sendCommand`, 
which sends a `Text` based `Command` to a JavaScript `Engine`.

```Haskell
sendCommand :: Engine -> Command -> IO ()
```

There are also ways asynchronously calling ...

```Haskell
sendProcedure :: Engine -> Procedure a -> (a -> IO a) -> IO ()
```





