# Ketero configuration

Read by the Ketero Config Server. Later files in this list override earlier ones:

1. `application.yml`: all services
2. `application-{profile}.yml`: all services in one profile
3. `{service}.yml`: one service
4. `{service}-{profile}.yml`: one service in one profile

Profiles are `dev` and `docker`. Never put secrets here: use placeholders such as
`${DB_PASSWORD}`, which each service fills in from its own environment variables.
