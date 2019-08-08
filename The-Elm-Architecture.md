JavaScript bridge supports the Elm Architecture as a way of structuring updatable widgets that are rendered in the browser.

The key overloading is 'Widget', that takes a 'model', a return a 'Remote' structure that is used to both
render the 'Widget', and return the updated 'model' after any interaction.

```Haskell
class Widget model msg where
  widget :: model -> Remote msg
```

Taking the classic counter example, we would write.

```Haskell
newtype Counter = Counter Int
  deriving (Eq, Ord, Enum, Num, Show)

instance Widget Counter Counter where
  widget (Counter n) = object
        [ ("down", wait $ Counter (n-1))
        , ("text", send (show n))
        , ("up"  , wait $ Counter (n+1))
        ]

main = do
   ...
     ... elmArchitecture $ Counter 0 
````

That is, a 'Counter' widget contains three 'Remote' widgets, 
 * a "down" widget that returns the counter decremented, 
 * a "text" widget that shows the value of the counter, and 
 * an "up" widget, that returns the counter incremented.

`object`, `wait` and `send` are all Elm Architecture primitives.

```Haskell
object :: [(Text, Remote msg)] -> Remote msg
wait :: a -> Remote a
send :: ToJSON a => a -> Remote msg
```

## The Elm Architecture Revisited

What is this got to the with Elm Architecture. This is a recasting. To quote the Elm documentation, [t]he logic of every Elm program will break up into three cleanly separated parts:

 * Model — the state of your application
 * Update — a way to update your state
 * View — a way to view your state as HTML

```Haskell
data Model = ...
update :: Msg -> Model -> Model
view :: Model -> Html Msg
```


In EAR, the Model is the also a immutable value, and the 'View' also describes content, as well as returning messages, however, where possible the return message **is** the updated value. 

We can recast the earlier example to use explicit messages

```Haskell
data Update = Up | Down

update :: Update -> Counter -> Counter
update Up   (Counter n) = Counter (n + 1)
update Down (Counter n) = Counter (n - 1)

instance Widget Counter Update where
  widget (Counter n) = object
        [ "down" := wait $ Down
        , "text" := send (show n)
        , "up"   := wait $ Up
        ]

instance Widget Counter Counter where
  widget c = fmap (flip update c) $ widget c
```


