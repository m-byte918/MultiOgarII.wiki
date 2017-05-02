## Not Vanilla enough for me!
We know that and are trying our best to improve the overall physics while maintaining a great performance.

## Perfect Popsplits
Change these lines of code in Entity/Virus.js in order to increase/decrease the chance of popsplits. (Play around with the numbers until you get something great!

```javascript
var v = c.isMoving ? 4 : 4.5;
var exp = (Math.random() * (v - 3.33)) + 3.33;
```

## Client-Related Issues
We can't help with client sided issues. You'd have to ask the people that made your client for information on that.

## TypeError: Cannot read property 'destroy' of null.
Fixed in https://github.com/Megabyte918/MultiOgar-Edited/pull/446.

## SyntaxError: Use of const in strict mode.
Requires Node.js Update: https://github.com/JaraLowell/OgarServ/issues/172#issuecomment-279242778

## Now that unshift is replaced with push, popsplits hardly work! Help?
We're working on a fix for this, so please stop pestering us with popsplit issues, as this is the issue with popsplits, even if you had 5000 max pieces, you would still have the chances of ending in 2 pieces. We're trying to fix it! We added unshift because we focus more about doublesplitting than popsplitting, if you want popsplits and pushsplits back (with the sacrifice of some performance) you have to make a few changes.
First change your onAdd "function" in PlayerCell.js to:
```javascript
PlayerCell.prototype.onAdd = function (gameServer, popsplited) {
     // Add to player nodes list
    if (!popsplited) this.gameServer.nodesPlayer.unshift(this);
    else {
    this.gameServer.nodesPlayer.push(this);
    }
};
```
Change line 59 of the Virus.js file to:
```javascript
this.gameServer.splitPlayerCell(c.owner, c, angle, big[k], true);
```
And line 64 to:
```javascript
this.gameServer.splitPlayerCell(c.owner, c, angle, minSize, true);
```
Replace your "splitPlayerCell" function in GameServer.js to:
```javascript
GameServer.prototype.splitPlayerCell = function(client, parent, angle, mass, popsplited) {
    var size = Math.sqrt(mass * 100);
    var size1 = Math.sqrt(parent._sizeSquared - size * size);

    // Too small to split
    if (isNaN(size1) || size1 < this.config.playerMinSize) 
        return;

    // Remove size from parent cell
    parent.setSize(size1);

    // Create cell and add it to node list
    var newCell = new Entity.PlayerCell(this, client, parent.position, size);
    newCell.setBoost(this.config.splitVelocity * Math.pow(size, 0.0122), angle);
    this.addNode(newCell, popsplited);
};
```
And Finally change your addNode function in GameServer.js to:
```javascript
GameServer.prototype.addNode = function(node, popsplited) {
    // Add to quad-tree & node list
    var x = node.position.x;
    var y = node.position.y;
    var s = node._size;
    node.quadItem = {
        cell: node, // update viewbox for players
        bound: { minx: x-s, miny: y-s, maxx: x+s, maxy: y+s }
    };
    this.quadTree.insert(node.quadItem);
    this.nodes.push(node);
    
    // Adds to the owning player's screen
    if (node.owner) {
        node.setColor(node.owner.color);
        node.owner.cells.push(node);
        node.owner.socket.packetHandler.sendPacket(new Packet.AddNode(node.owner, node));
    }

    // Special on-add actions
    node.onAdd(this, popsplited);
};
```

## Add this. Add that.
The main goal of this project is to enable a lag free environment for players to enjoy. What's the point of so many features if you can't use them? Adding features is like having a droplet of water coming out of your facquet every second. Eventually those features will add up to insane lag