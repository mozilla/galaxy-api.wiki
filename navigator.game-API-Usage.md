# Setup
Import `include.js` and configure the game name:

```js
<script src="http://localhost:5000/static/include.js"></script>
<script type="text/javascript">
    navigator.game.configure('game_name');
</script>
```

# Functions

###`authenticate()`
Authenticates the user. This is already done on page load, so you don't usually have to call this manually.

###`playing()`
Starts playing the game. Needs to be done after authentication and before any other game functions are called.

###`getFriends()`
Returns a `promise` object that contains a list of friends.

Usage:
```js
<script type="text/javascript">
function requestFriends() {
    navigator.game.getFriends().then(function (data)  {
        // success handler goes here
        if (!data || data.length <= 0) {
            data = "No friends :(";
        }
        alert('Online friends with this game:\n' + data);
    }, function (data) {
        // failure handler goes here
    })
}
</script>
<button onclick="requestFriends();">Get friends that have played this game</button>
```


WIP