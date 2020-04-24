# Overview
To fit your needs, you can customize almost everything in this package. But at first it can be a little tricky to understand how this works so this presentation will give you a first overview of this package and it's principles.

![Class diagram](https://github.com/SmallProdGame/NetworkingMMNode/blob/master/wiki/class-diagram.png)

In this image, you can see the different classes in this package. It can be very scary at first but it's not that complex.

First thing first, the **Player class**, an object of this class is created every time a new player connect to the server. With the same logic, an object of the **GameServer class** is created every time a new game server connect to the server. Now that is done, let's talk about the most important thing here: **the Match class**.

The **Match class** is the center of this package, it is the link between everything and it has to be! In your game, the most important thing is the match, so here too!

We will give you more information about all this classes later but what you should remember is that a match contains **teams** composed by one or more **player**. A **match** can be started if a **GameServer** has been affected or still in the lobby. A **match** can have a lot of options to custom it like a **map**, a **type** or a **password**.

That's all for now! 