It is really easy to start using this package.

# Installation
First thing first, you should add this package to your project:

```
npm install @smallprod/game-networking-mm
```
or

```
yarn add @smallprod/game-networking-mm
```

# Index
Now in your index.js or whatever is your entrypoint, you can add this:

```js
const MatchMaking = require('@smallprod/game-networking-mm');

MatchMaking.startServers(8081, 8080);
```

or if you prefer Typescript:

```ts
import MatchMaking from '@smallprod/game-networking-mm';

MatchMaking.startServers(8081, 8080);
```

This will create the "user server" on the port 8080 and the "game server server" on the port 8081.

**That's it you can now run your project and your two servers will be running!**