## Setup

Environment files are provided to configure the services that will be spawned through Docker compose.

A base `.env.example` file is provided in the root folder of theproject. You can rename it `.env` and set the environmental variable accordingly before launching the application.

| ENV Var        | Description                                       |
|:---------------|:--------------------------------------------------|
|DB_HOST         | Endpoint of the database                          |
|DB_PORT         | Port on which the database listens                |
|DB_USER         | User to connect to the database                   |
|DB_PASSWORD     | Password to connect to the database               |
|DB_ROOT_PASSWORD| Password to connect to the database with root user|
|DB_NAME         | Selected database to connect to                   |
|SALT_ROUND      | \# salt round using to hash passwords             |
|SMTP_HOST       | Host of the SMTP server                           |
|SMTP_PORT       | Port on which the SMTP server listens             |
|SMTP_SECURE     | Whether the SMTP server uses secure connection    |
|SMTP_USER       | User to connect to the SMTP server                |
|SMTP_PASSWORD   | User to connect to the SMTP server                |
|SMTP_FROM_NAME  | The sender in the SMTP sent emails                |
|SMTP_FROM_EMAIL | The sender email in the SMTP sent emails          |
|SMTP_ENV        | Set development or release for Node               |

Other service-specific variables should not require any changes. Those can be set in the `docker-compose.yml` file.

| Service   | ENV Var            | Desciption                                               | Default |
|:----------|:-------------------|:---------------------------------------------------------|:--------|
| mariadb   |MARIADB_DATABASE    |Database to connect to                                    | DB_NAME from .env|
|           |MARIADB_USER        |User that connects to the MariaDB instance                | DB_USER from .env|
|           |MARIADB_PASSWORD    |Password used to connect to the MariaDB instance          | DB_PASSWORD from .env|
|           |MARIADB_ROOT_PASWORD|Root user password used to connect to the MariaDB instance| DB_ROOT_PASSWORD from .env|
|nextjs-app |DB_HOST             |Database to connect to                                    | The mariadb service|
|           |DB_PORT             |Port to connect to for the database                       | MariaDB default (3306) |
|           |APP_BASE_URL        |Endpoint of the Node app                                  |localhost (nginx service listens on localhost)|
|ws-server  |HOSTNAME            |Host of the WebSocket Server                              |localhost (uses default port 8888)|
|           |WS_PORT             |Port on which the WebSocket Server listens                |8888|
|nginx      |NGINX_HOST          |Host of Ngnix                                             |localhost|
|           |NGINX_PORT          |Port on which Ngnix listens                               |Nginx default (80)|

## Launch

From the root folder of the project, you can start the application locally through the provided Docker Compose file

```sh
docker compose up -d
```