# Containers

## Building

Before building images for dashboard, supervisor, distributor and repository, make sure the information provided by the `production.py` files are correct.
 
    > sudo docker build -t <repo>/<name>:<tag> .

Example

    > sudo docker build -t glimpse/dashboard:v1 .

## Starting
On the first run you use the RUN command. Later on, if the container has data you need after a restart/stop, you should use START:

    > sudo docker start glimpse/database:v1

## database
Start this one first

    > sudo docker run -d -p 5432:5432 --name database glimpse/database:v1

If the database is empty you have to fill it with the help of the dashboard-container.

### Using a separate data volume

You might want to separate PostgreSQL's data from the its application by using a [data volume](https://docs.docker.com/userguide/dockervolumes/).
First you will need to create a container which stores this data:

    > docker run -v /var/lib/postgresql/9.3/main --name database-data busybox

Next, you need to run the database container and include the database-data volume:

    > docker run -d -p 5432:5432 --volumes-from database-data --name database glimpse/database:v1

## dashboard
First start: Run migrate and loaddata to fill database:

    > sudo docker run --rm glimpse/dashboard:v1 /bin/bash -c 'cd /var/www/dashboard && bin/python manage.py migrate'
    > sudo docker run --rm -v <path-to-data.json>:/var/www/dashboard/data.json glimpse/dashboard:v1 /bin/bash -c 'cd /var/www/dashboard && bin/python manage.py loaddata data.json'

After a pull you have to run collectstatic, makemigrations and migrate:

    > sudo docker run --rm glimpse/dashboard:v1 /bin/bash -c 'cd /var/www/dashboard && bin/python manage.py collectstatic <<< yes'
    > sudo docker run --rm glimpse/dashboard:v1 /bin/bash -c 'cd /var/www/dashboard && bin/python manage.py makemigrations'
    > sudo docker run --rm glimpse/dashboard:v1 /bin/bash -c 'cd /var/www/dashboard && bin/python manage.py migrate'

Normal start:

    > sudo docker run -d --name dashboard glimpse/dashboard:v1

## supervisor, distributor, repository

Nginx has to be started after `<project>`. Make sure you have all the right keys and certificates, otherwise nginx won't run.

    > sudo docker run -d --name <project> glimpse/<project>:v1
    > sudo docker run -d -p 80:80 -p 443:443 --volumes-from <project> -v <path-to-nginx-sites>:/etc/nginx/sites-enabled/ -v <path-to-keys>:/srv/keys glimpse/nginx:v1

## nginx

The nginx docker files contain server configs for all apps, i.e. for dashboard, distributor, repository and supervisor.
Before building the nginx image, make sure to exclude, e.g. .dockerignore file, the server configs not needed for the specific server.

**Example:**

Let's say the server is to run only dashboard and distributor.
Before building the nginx docker image, the configs for repository and supervisor should therefore be excluded, otherwise there might be errors.

    > cd glimpse_server/docker_nginx
    > echo nginx/repository > .dockerignore
    > echo nginx/supervisor >> .dockerignore

    > docker build -t glimpse/nginx:v1 .