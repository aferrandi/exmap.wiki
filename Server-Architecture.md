On the server side everything is done in parallel, using [actors](https://en.wikipedia.org/wiki/Actor_model).
Actors are disposed as a tree, where the root is the **System** actor, which acts as a router to the messages coming from the clients and the external applications, as well as loading projects as actors when requested.

Immediately under the System actor, the **Project** actor (one for each project loaded by System) acts as a router to the messages for the project's views and collections, as well as loading/storing parts of the project as requested.

The **Calculation** actor (one for each calculation in the project) recalculates the calculation's formula when one of the dependent maps changes and propagates the calculated map to the dependent actors in the project.  

The **View** actor  (one for each view in the project) sends the view to the web clients that are subscribed to it when one of its maps changes, through the **Events** actor.

![Server Actors](https://github.com/aferrandi/exmap/blob/master/docs/server_actors.png)

**Load** and **Store** actors are used to load/store projects and parts of them.
The **Log** actor is used for the system logs: all actors can use it to document what happens inside them.