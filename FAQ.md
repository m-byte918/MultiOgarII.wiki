# FAQ

## Not vanilla enough physics

We know that and are trying our best to improve the overall physics while maintaining a great performance.

## Perfect Popsplits
### Change these lines of code in Virus.js in order to increase/decrease the chance of popsplits
```
var v = c.isMoving ? 4 : 4.5; // If the player is being popsplited change v to a smaller value

var exp = (Math.random() * (v - 3.33)) + 3.33;
//controls how many [big] cells popout by selecting a random value in between "v" and 3.33 using Math.random()
//Decrease: more big cells popout. Increase: less big cells popout.

exp = 2;

//controls the size of the "big" cells that popout. decrease: increase the size of cells that popout. increase: decrease 
the size of cells that popout
```

## Client-Related Issues
### These include but, not limited to:
1. Zoom size

2. Disconnection

3. Most/Any protocol Modification

4. And of course, the abomination of MultiOgar-Edited: Skins!

 Unfortunately, skins were patched in the vanilla client and are now client-sided. Miniclip even managed to block you from   using a skin so others can see.

## [FATAL] TypeError: Cannot read property 'destroy' of null.

 As a result of the ws module updating this "bug" was created. If you do not have the latest version of MultiOgar-Edited.

 It is recommended you do so. As several bugs were fixed in https://github.com/Megabyte918/MultiOgar-Edited/pull/446

## SyntaxError: Use of const in strict mode.
 This can be fixed by updating your nodejs version to the latest. See here: https://github.com/JaraLowell/OgarServ/issues/172#issuecomment-279242778

## Add this. Add that.
 The main goal of this project is to enable a lag free environment for players to enjoy.

 What's the point of so many features if you can't use them?

 Adding features is like having a droplet of water coming out of your facquet every second.

 Eventually those features will add up to insane lag