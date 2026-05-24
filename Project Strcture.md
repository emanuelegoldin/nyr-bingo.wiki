This section provides a general overview of the project structure.

## Docker Compose File

The `docker-compose.yml` file contains the Docker Compose configuration for the project, which defines how the different services are orchestrated together. It is Used for local development and testing.

The Dockerfiles in the `docker/` directory are used to build the individual images for each service.

## Documentation

|Folder |
|:------|
|`docs/`|

### Subfolders

- `database/`: Contains descriptions of the migration files (migrations.md).

## Database Migrations

|Folder               |Service Name |
|:--------------------|:------------|
|`database-migration/`|flyway       |

We use [Flyway](https://documentation.red-gate.com/flyway) to track database migraitons. Each migration is stored in a `.sql` file with the name prefixed with the version it migrates to.

### Subfolders

- `docker/`: service-configuartion related files.

## Database

|Folder      |Service Name |
|:-----------|:------------|
|`database/` |mariadb      |

We use [MariaDB](https://mariadb.com/docs) to persist data from the base Next.Js app.

### Subfolders

- `docker/`: service-configuartion related files.
- `mariadb-init/`: contains initialization scripts to define the database schema.
- `scripts/`: contains SQL scripts for documentation purposes (i.e., once ready to be deployed, they will be placed in a migration).

## Next.js App

|Folder      |Service Name |
|:-----------|:------------|
|`nextjs/`   |nextjs-app   |

Contains the source code for the Next.js application. We used Next.js with TypeScript and React to develop the base app.

### Subfolders

- `src/`: Contains the source code for the Next.js application.
- `docker/`: Contains the Docker configuration files for the project.
  - Dockerfile.nextjs: Dockerfile for the Next.js application.
- `public/`: Contains static assets for the frontend, such as images and stylesheets.
- `uploads/`: Contains user-uploaded files, such as profile pictures and resolution images. Usually not relevant for development.
- `specs/`: Contains Markdown files with specifications for the project, such as API specifications and user stories.

## Nginx

|Folder      |Service Name |
|:-----------|:------------|
|`nginx/`    |nginx        |

Contains the Nginx configuration for the project. Represent the entrypoint for the project after it is launched.

### Subfolders \& Files

- `docker/`: Contains the Docker configuration files for the project.
  - Dockerfile.nginx: Dockerfile for the Nginx web server.
- `nyr-bingo_nginx.conf`: Contains the Nginx configuration, which is used to serve the frontend and backend applications.

## WebSocket Server

|Folder      |Service Name |
|:-----------|:------------|
|`ws-server/`|ws-server    |

Implements real-time behavior in the base application.

### Subfolders \& Files

- `server.ts`: Contains the source code for the websocket server.
- `messages/`: Contains the message definitions for the websocket communication.

## PhpMyAdmin

|Service Name |
|:------------|
|phpmyadmin   |

Spawn a PhpMyAdmin container for faster debugging of the database during development.

It is mostly used to inpsect the execution of database migration and delete failed runs.

Another use case is to quickly test behavior of stored procedures and prototype schema alteration by directly executing SQL scripts.

In the latter use case, please consider wrapping SQL scripts in a transaciton to rollback in the end to test safely and avoid messing up the database structure.

You can access it at `localhost:8080` and use the credentials defined for the mariadb service to log in.