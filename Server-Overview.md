The server is the central component of the game infrastructure — it is responsible for game server logic, player data management, network communication with clients, and web APIs (panel/admin, statistics).

## What is a Server?
* Implements server-side game mechanics (maps, NPCs, events, combat, player resources).
* Handles network connections from clients (protocols/gateways) and packet flow.
* Provides web APIs and static resources (panel, wwwroot files).
* Manages a persistent database (SQLite/MySQL) and schema migrations.

## Main components
* Intersect.Server — web/server application project (ASP.NET host / exe).
* Intersect.Server.Core — game logic core (entities, maps, pathfinding, event logic, databases).
* Intersect.Server.Core/Database — data access layer, migrations, seed.
* wwwroot — static web resources (CSS/JS/icons) used by the web interface.

## Database and migrations
* The server supports SQLite and MySQL (check appsettings and providers in the code).
* Migrations are located in the `Migrations/Myql` and `Database/DataMigrations` directories — use `migration` commands when updating the schema.
* Regularly back up your database files (for SQLite) or dump backups (for MySQL).