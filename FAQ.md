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

## [FATAL] TypeError: Cannot read property 'destroy' of null.
Fixed in https://github.com/Megabyte918/MultiOgar-Edited/pull/446.

## SyntaxError: Use of const in strict mode.
Requires Node.js Update: https://github.com/JaraLowell/OgarServ/issues/172#issuecomment-279242778

## Add this. Add that.
The main goal of this project is to enable a lag free environment for players to enjoy. What's the point of so many features if you can't use them? Adding features is like having a droplet of water coming out of your facquet every second. Eventually those features will add up to insane lag