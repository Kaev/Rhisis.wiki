Since our goal is to provide a scalable and maintainable emulator, we spent time thinking about the architecture of the project. 
The FlyFF game philosophy is to have a “server” with several “game servers” connected. 
For example, we would have:
```
Rhisis (Server)
   - Channel 1 (Game server)
   - Channel 2 (Game server)
   - Channel 3 (Game server)
   - Channel N (Game server)
```
All the game servers would be connected to their main server, in our example, all channels are connected to the "Rhisis" server.
Each servers are also connected to a "Login Server" that handles the authentication requests from the clients and also manages all the servers.
We will have one Login Server and every server (that we can call Cluster) and Game Server (channels) will connect to him.
This is how it looks like:
```
Login Server (Master)
   - Rhisis (Cluster Server)
	   - Channel 1 (Game Server)
	   - Channel 2 (Game Server)
	   - Channel N (Game Server)
   - Shade (Cluster Server)
	   - Channel 1 (Game Server)
	   - Channel 2 (Game Server)
	   - Channel N (Game Server)
   - Bubble(Cluster Server)
	   - Channel 1 (Game Server)
	   - Channel 2 (Game Server)
	   - Channel N (Game Server)
   - Etc...
```
The main goal of this architecture is that we can split the server charge through the different channels, or broadcast messages on each channels.

Beside this, the project is divided in 3 distinct parts.
The **Rhisis.Core** library contains all the common structures and business methods. The **Rhisis.Database** library is the DAL (Data Access Layer) that access the database.
And finally the 3 **servers** (Login, Cluster and World).

### Rhisis.Core

### Rhisis.Database

### Rhisis.Login

### Rhisis.Cluster

### Rhisis.World

