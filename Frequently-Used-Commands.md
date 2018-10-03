## Docker Commands:

This command is used to build the docker containers in order to run a local environment:

`docker-compose build`

This command is used to start up the docker containers:

`docker-compose up`

This command is to log into a desired container that is running, so you can run commands related to the container like `py.test` and `makemigrations`:

`docker exec -t -i [CONTAINER ID] bash`

## Python Commands:

These commands can only be used when you are logged into the Docker container running Django.

Run this command to run all of the unit tests for the Django side of the web application:

`py.test`

Run this command in order to run tests associated with a specific Python app. This command is useful for debugging new unit tests created for a new feature:

`py.test path/to/tests`

This command is for making all of the migrations for the backend models:

`python manage.py makemigrations`

This is to migrate all of the new migrations:

`python manage.py migrate`