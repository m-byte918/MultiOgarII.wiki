## Not Vanilla enough for me!
We know that and are trying our best to improve the overall physics while maintaining a great performance.

## Perfect Popsplits
To make easier popsplits, mess with these physics for whatever you like to your standards:

```javascript
var exp = Math.random() * (4.5 - 3.33) + 3.33;
        while (threshold / exp > 24) {
            threshold /= exp;
            exp = 2;
            big.push(threshold >> 0);
        }
```

## Client-Related Issues
We can't help with client sided issues. You'd have to ask the people that made your client for information on that.

## TypeError: Cannot read property 'destroy' of null.
Fixed in https://github.com/Megabyte918/MultiOgar-Edited/pull/446.

## SyntaxError: Use of const in strict mode.
Requires Node.js Update: https://github.com/JaraLowell/OgarServ/issues/172#issuecomment-279242778

## Now that unshift is replaced with push, popsplits hardly work! Help?
We're working on a fix for this, so please stop pestering us with popsplit issues, as this is the issue with popsplits, even if you had 5000 max pieces, you would still have the chances of ending in 2 pieces. We're trying to fix it! We added unshift because we focus more about doublesplitting than popsplitting, if you want popsplits and pushsplits back you have to change:
```javascript
PlayerCell.prototype.onAdd = function (gameServer) {
    // Add to player nodes list
    this.color = this.owner.color;
    this.owner.cells.push(this);
    this.owner.socket.packetHandler.sendPacket(new Packet.AddNode(this.owner, this));
    this.gameServer.nodesPlayer.unshift(this);
};
```
to
```javascript
PlayerCell.prototype.onAdd = function (gameServer) {
    // Add to player nodes list
    this.color = this.owner.color;
    this.owner.cells.push(this);
    this.owner.socket.packetHandler.sendPacket(new Packet.AddNode(this.owner, this));
    this.gameServer.nodesPlayer.push(this);
};
```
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

edit ./src/enum/userRoles.json - change password and ip. Or leave blank ip if you don't want to restrict another. Then ./run/console-plus.js , connect to game and type /login {YOURPASSWORD} in game chat

## Add this. Add that.
The main goal of this project is to enable a lag free environment for players to enjoy. What's the point of so many features if you can't use them? Adding features is like having a droplet of water coming out of your facquet every second. Eventually those features will add up to insane lag