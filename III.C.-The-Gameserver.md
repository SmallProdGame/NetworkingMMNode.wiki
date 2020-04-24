For some specific cases, you will maybe want to customize the **Gameserver** class. In order to satisfy you as much as possible, it is possible and we will show you how to do it right now.

First thing first, make sure that you are all set up with the [quick start](https://github.com/SmallProdGame/NetworkingMMNode/wiki/I.-Quick-Start). Now that everything is good we can begin.

Let's create our own gameserver class:
```ts
// gameserver.custom.ts

import { GameServer } from './';
import { Socket } from 'net';

export default class MyGameserverCustom extends GameServer {
  constructor(socket: Socket) {
    super(socket);
  }

  // Here you can override as much method as you want and create your own
}
```

This class works the same as the **Player** class so you will also be able to **register some events** and to use the `send()` method to send a message to the game server.

You just made your own Gameserver class but it's not done yet.

For this to work, you will have to add this line before you start the servers:
```ts
MatchMaking.manager.setGameServerCreator(
  (socket: Socket) => new MyGameserverCustom(socket),
);
```

You are all set! And you are now ready to do everything you want with this package!! Well done!