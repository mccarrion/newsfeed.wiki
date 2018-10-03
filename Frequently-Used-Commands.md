## Docker Commands:

`docker-compose build`

This command is used to build the docker containers in order to run a local environment.

`docker-compose up`

This command is used to start up the docker containers.

`docker exec -t -i [CONTAINER ID] bash`

This command is to log into a desired container that is running, so you can run commands related to the container like `py.test` and `makemigrations`.