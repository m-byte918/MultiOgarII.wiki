## Not Vanilla enough for me!
We know that and are trying our best to improve the overall physics while maintaining a great performance.

## Client-Related Issues
We can't help with client sided issues. You'd have to ask the people that made your client for information on that.

## SyntaxError: Use of const in strict mode.
Requires Node.js Update: https://github.com/JaraLowell/OgarServ/issues/172#issuecomment-279242778

## Show minions in leaderboard
If you want to show minions in leaderboard, modify the line #28 from gamemode FFA.js or your gamemode custom with base (https://github.com/Megabyte918/MultiOgar-Edited/blob/master/src/gamemodes/FFA.js#L28), and this.
```javascript
player.socket.isConnected == false || player.isMi)
```
to
```javascript
player.socket.isConnected == false)
```

## How to login?

edit ./src/enum/userRoles.json - change password and ip. Or leave blank ip if you don't want to restrict another. Then open your server , connect to game and type `/login password` in the chat

## Add this. Add that.
The main goal of this project is to enable a lag free environment for players to enjoy. What's the point of so many features if you can't use them? Adding features is like having a droplet of water coming out of your facquet every second. Eventually those features will add up to insane lag