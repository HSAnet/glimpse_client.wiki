# Containers

## Building

Before building images for dashboard, supervisor, distributor and repository, make sure the information provided by the `production.py` files are correct.
 
    > sudo docker build -t <repo>/<name>:<tag> .

Example

    > sudo docker build -t glimpse/dashboard:latest .

## Starting
On the first run you use the RUN command. Later on, if the container has data you need after a restart/stop, you should use START:

    > sudo docker start glimpse/database

## database
Start this one first

    > sudo docker run -d -p 5432:5432 --name database glimpse/database

If the database is empty you have to fill it with the help of the dashboard-container.

## dashboard
First start: Run migrate and loaddata to fill database:

    > sudo docker run --rm glimpse/dashboard /bin/bash -c 'cd /var/www/dashboard && bin/python manage.py migrate'
    > sudo docker run --rm -v <path-to-data.json>:/var/www/dashboard/data.json glimpse/dashboard /bin/bash -c 'cd /var/www/dashboard && bin/python manage.py loaddata data.json'

Normal start:

    > sudo docker run -d --name dashboard glimpse/dashboard

## supervisor, distributor, repository

Nginx has to be started after `<project>`. Make sure you have all the right keys and certificates, otherwise nginx won't run.

    > sudo docker run -d --name <project> glimpse/<project>
    > sudo docker run -d --name nginx -p 80:80 -p 443:443 --volumes-from <project> -v <path-to-nginx-sites>:/etc/nginx/sites-enabled/ -v <path-to-keys>:/srv/keys glimpse/nginx

## nginx

The nginx docker files contain server configs for all apps, i.e. for dashboard, distributor, repository and supervisor.
Before running the nginx container, make sure to exclude, i.e. remove, the server configs not needed for the specific server.

**Example:**

Let's say the server is to run only dashboard and distributor.
Before running the nginx docker container, the configs for repository and supervisor should therefore be removed, otherwise there might be errors.

    > rm ~/glimpse_server/docker_nginx/nginx/{repository,supervisor}
    > docker run -d -p 80:80 -p 443:443 --volumes-from dashboard --volumes-from distributor -v ~/glimpse_server/docker_nginx/nginx:/etc/nginx/sites-enabled/ -v <path-to-keys>:/srv/keys glimpse/nginx

## Putting it all together

In the [glimpse_server](https://github.com/HSAnet/glimpse_server) repository there are two scripts, [nginx_dashboard_distributor.sh](https://github.com/HSAnet/glimpse_server/blob/master/nginx_dashboard_distributor.sh) and [nginx_supervisor_repository.sh](https://github.com/HSAnet/glimpse_server/blob/master/nginx_supervisor_repository.sh).
They make sure that old containers are stopped and removed, and afterwards start the containers in the right order.

Remember the following things
* the glimpse_server repository must lie in the user's home directory
* deployment keys must lie in the `/srv/keys` directory
* always use the `latest` tag on docker images, if necessary run `docker tag glimpse/<project>:<version> glimpse/<project>` which will tag a specific image

## SSH and service updates
Use

    > ssh -i ~/glimpse_rsa root@$(docker inspect --format '{{ .NetworkSettings.IPAddress }}' <container_name>)

to connect into a container. The glimpse_rsa key is in the glimpse_private repository.

To update something

    > cd /var/www/glimpse_{service}
    > git pull --recurse-submodules
    > source bin/activate
    > python manage.py collectstatic

For dashboard:

    > python manage.py makemigrations
    > python manage.py migrate

Don't forget to check in new migration files!

Restart service

    > sv restart {service}
