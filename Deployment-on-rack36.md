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
    $ sudo -u www-data -s
    $ echo production > .target
    $ git submodule init
    $ git submodule update
    $ bin/python manage.py createsuperuser
    $ bin/python manage.py makemigrations
    $ bin/python manage.py migrate
    $ bin/python manage.py loaddata data.json
    $ bin/python manage.py collectstatic
    $ sudo /etc/init.d/dashboard restart
    $ sudo /etc/init.d/nginx restart
