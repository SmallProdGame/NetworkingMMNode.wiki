Here you will learn how to customize the Match class by overriding it.

First thing first, make sure you have done the [quick start](https://github.com/SmallProdGame/NetworkingMMNode/wiki/I.-Quick-Start). Now that you are all set, we will create our new Match class!

*Here we will do everything in Typescript but you can easily change it in JavaScript.*

```ts
// match.custom.ts

import { Match, TeamMatch } from '@smallprod/game-networking-mm';

export default class MyCustomMatch extends Match {
  constructor(
    maxUser: number,
    minUser: number,
    map: string,
    type: string,
    password: string,
    nbPlayersPerTeam: number,
    allowedGap: number,
  ) {
    super(maxUser, minUser, map, type, password, nbPlayersPerTeam, allowedGap);
  }

  // Override
  public onTeamJoin = (
    team: MatchTeam,
    affectedTeam: MatchTeam | null = null,
  ) => {};

  // You can override a lot of other things here
}
```

So here what we are doing is a little dumb as no team will be able to join a match anymore but it is just an example, you can do whatever you want.

We are experiencing a little issue here, we get an error when we try to call a method from super (`super.myMethod()`) so if you want to call the parent method, you should not override it. We know that it can be really annoying so we are trying to figure out what is wrong.

Well, so we just create our own match class, this can be very useful if we want to make team for example as now the teams are always composed by one player.

But we are not done yet, we now need to explicitly say that we want to use this new class. To do that, you will have to override the **Player** class, if you don't know how to do this, just go [here](https://github.com/SmallProdGame/NetworkingMMNode/wiki/III.A.-The-Player) and come back after.

So in our new player class let's add this method:
```ts
protected createMatch = (
    maxUser: number,
    minUser: number,
    map: string,
    type: string,
    password: string,
    nbPlayersPerTeam: number,
    allowedGap: number,
  ) => {
    return new MyCustomMatch(
      maxUser,
      minUser,
      map,
      type,
      password,
      nbPlayersPerTeam,
      allowedGap,
    );
  };
```

This will just override the default match class by our new class.

That's it, you just override the **Match** class like a boss!