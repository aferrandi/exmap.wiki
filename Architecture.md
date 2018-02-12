Exmap is a web, client/server, single page application.
Web clients are connected to the server through websockets. In this way changes in the views content is displayed live in the clients.

All clients can:
* display [views](Views)
* edit [views](Views), [calculations](Calculations), [maps](Maps)

![Architecture](https://github.com/aferrandi/exmap/blob/master/docs/architecture.png)

The structures of projects, maps, views, calculations are stored as files in the file system.
The content of the maps has to be loaded from databases or changed by external applications via REST. These features are not available now but they are planned for a near future.
