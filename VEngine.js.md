# VEngine.js

VEngine.js is the main libaray, containing functions to executing loops.

## Functions

> **Create a sceene** _- Require VSceene.js_

### `createScene(name, fun)`

>     name - The name of the VScene.
>     fun - The function to be run when scene is called.
>     return: undefined

***

> **Run a sceene** _- Require VSceene.js_

### `run(name, [pram1, ..., pram10])`

>     name - The name of the VScene.
>     pramx - Up to 10 function parameters to parse to the scene's function.
>     return: the value returned from fun.

***

> **framerate** _- Require VEngine.js_

### `framerate(fps, [ths])` or `framerate('true', [ths])`

>     fps - Target fames per second.
>     thd - Set the thredshold in percent (< 1) or max dropped frames (>= 1).
>     'true' - Function will instead return wether the current framerate is within thredshold.
>     return: Current framerate.

***

> **Loop a function** _- Require VEngine.js_

### `loop(fun)`

>     fun - The function to loop.
>     return: true if stopped.

***

> **Run a function at load** _- Require VEngine.js_

### `load(fun)`

>     fun - The function to run at load.
>     return: undefined

***

> **Stop loop** _- Require VEngine.js_

### `unloop()`

>     return: undefined

***

## Variables

### `frame`

>     The current numbers of frames executed