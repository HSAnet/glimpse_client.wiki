Preconditions
- directory /var/www with owner www-data 
- ssh-keys in /var/www/.ssh
- ssh-keys as deployment keys in github repos
- ssh-config in /var/www/.ssh/config:

```
Host github.com
HostName github.com
User git
IdentityFile /var/www/.ssh/database/id_rsa

Host dashboard.github.com
HostName github.com
User git
IdentityFile /var/www/.ssh/dashboard/id_rsa

Host distributor.github.com
HostName github.com
User git
IdentityFile /var/www/.ssh/distributor/id_rsa
```

Pull and build

    $ cd /var/www
    $ sudo -u www-data git clone git@dashboard.github.com:HSAnet/glimpse_dashboard.git dashboard
    $ sudo chown faath:faath dashboard -R # Hack to have rights for building
    $ cd dashboard
    $ make VIRTUALENV_PYTHON_BINARY=python3
    $ cd ..
    $ sudo chown www-data:www-data ../dashboard -R
    $ echo production | sudo -u www-data tee .target
    $ sudo -u www-data git submodule init
    $ sudo -u www-data git submodule update
    $ sudo -u www-data bin/python manage.py createsuperuser
    $ sudo -u www-data bin/python manage.py makemigrations
    $ sudo -u www-data bin/python manage.py migrate
    $ sudo -u www-data bin/python manage.py loaddata data.json
    $ sudo -u www-data bin/python manage.py collectstatic
    $ sudo /etc/init.d/dashboard restart
    $ sudo /etc/init.d/nginx restart
