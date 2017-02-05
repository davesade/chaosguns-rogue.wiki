This page contains notes about Fantasy Dungeon (https://github.com/tapio/7drl-2016) - a game built on top of the rot.js. We want to find good parts of code of this game and use them in the Chaos guns.

**Licences** - the game itself and rot.js lib can be used/copied/modified if the Copyright disclamers will be attached, plus name of Ondrej Zara can't be used for promotion purposes. (https://github.com/tapio/7drl-2016/blob/master/LICENSE.md)

**Textures**
It's using tileset in one image, which contains everything also an animations, to save http requests (https://github.com/tapio/7drl-2016/blob/master/assets/tileset.png)

**Movement**
It's using the rot.js's find path algorithm (https://github.com/tapio/7drl-2016/blob/master/js/dungeon.js#L80), so user clicks the tile and the game finds the shortest path to it. Also the game keeps information which tiles are passable and which are not (https://github.com/tapio/7drl-2016/blob/master/js/dungeon.js#L68)
This could be used if we update the code to be more general.

**Rendering**
Rendering ticks are invoked by requestAnimationFrame (https://developer.mozilla.org/en-US/docs/Web/API/window/requestAnimationFrame), which is definitely good approach.
(https://github.com/tapio/7drl-2016/blob/master/js/main.js#L12)
During one tick everything in the game is updated - the world, actor's movement, the visibility... Would be good to extract this logic, but some parts heavily depends on the game. Like check if specific item isn't target of the character's movement:
(https://github.com/tapio/7drl-2016/blob/master/js/actor.js#L114)
  
**Visibility**
The visibility is implemented with usage of rot.js ROT.FOV.PreciseShadowcasting (https://github.com/tapio/7drl-2016/blob/master/js/actor.js#L80), but seems that there is some bug, because this can't work: (https://github.com/tapio/7drl-2016/blob/master/js/actor.js#L73)
Also from the performance point of view, this could be optimazed: (https://github.com/tapio/7drl-2016/blob/master/js/actor.js#L70)

We need more information about how the rot.js's shadowcasting works to decide if to use this part of code or not.

**Fullscreen**
The fullscreen is implemented with this (https://developer.mozilla.org/cs/docs/Web/API/Element/requestFullScreen)
And since it's experimental technology, it doesn't work on iphone for instance. We should consider PWA technologies used for fullscreen (https://2048-opera-pwa.surge.sh).

**Things to improve**
* There is some dark overlay on whole screen when user click on the mobile device.
* Some rendering issues (blinks)
* The fullscreen doesn't work on iphone
* absence of scrolling on the map
* absence of zoom out 
* The movement system could be more smooth

More info will come later...