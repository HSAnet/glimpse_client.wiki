    $ python manage.py dumpdata --indent 2 > data.json
    $ sudo -u www-data bin/python manage.py loaddata data.json