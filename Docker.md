# Containers

## Building

    > sudo docker build -t <repo>/<name>:<tag> .

Example

    > sudo docker build -t glimpse/dashboard:v1 .

## database
Start this one first

    > sudo docker run --name postgres glimpse/postgres:v1

If the database is empty you have to fill it with the help of the dashboard-container

## dashboard
First start: Run migrate and loaddata to fill database:

    > sudo docker run --rm --link postgres:pg glimpse/dashboard:v1 /bin/bash -c 'cd /var/www/dashboard && bin/python manage.py migrate'
    > sudo docker run --rm --link postgres:pg glimpse/dashboard:v1 -v <path-to-data.json>:/var/www/dashboard/data.json /bin/bash -c 'cd /var/www/dashboard && bin/python manage.py loaddata data.json'
    > sudo docker run --rm  -v <path-to-data.json>:/var/www/dashboard/data.json --link postgres:pg glimpse/dashboard:v1 /bin/bash -c 'cd /var/www/dashboard && bin/python manage.py loaddata data.json'

After a pull you have to run collectstatic, makemigrations and migrate:

    > sudo docker run --rm --link postgres:pg glimpse/dashboard:v1 /bin/bash -c 'cd /var/www/dashboard && bin/python manage.py collectstatic  
    > sudo docker run --rm --link postgres:pg glimpse/dashboard:v1 /bin/bash -c 'cd /var/www/dashboard && bin/python manage.py makemigrations'
    > sudo docker run --rm --link postgres:pg glimpse/dashboard:v1 /bin/bash -c 'cd /var/www/dashboard && bin/python manage.py migrate'

Normal start:

    > sudo docker run --rm --name dashboard --link postgres:pg glimpse/dashboard:v1

## nginx
Start this one last

    > sudo docker run -p 80:80 --volumes-from dashboard -v <path-to-nginx-sites>:/etc/nginx/sites-enabled/ glimpse/nginx:v1



