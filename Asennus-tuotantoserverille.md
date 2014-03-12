Ohjelmien asennus
==========

Pakettien asennus
----------

    # asennetaan peruspaketit
    sudo aptitude install nginx git postgresql python-virtualenv uwsgi uwsgi-plugin-python

    # asennetaan pip installin vaatimat jutut
    sudo aptitude install python-dev libffi-dev libpq-dev

Käyttäjien ja ryhmien luominen
----------

    sudo adduser bottle
    
    # lisätään käyttäjätunnus "bottle" ryhmään "www-data"
    sudo usermod -a -G www-data bottle
    
    # luodaan postgresiin käyttäjätunnus "bottle" oikeuksilla createdb, createrole, no-superuser
    sudo -u postgres createuser -d -r -S bottle


Sivuston asennus
----------

    # vaihdetaan ensin bottle-käyttäjäksi
    sudo -u bottle bash

    # kloonataan roinat kotihakemistoon
    git clone https://github.com/spktklr/kansalaisrajoite.git

    # luodaan tietokanta
    createdb kansalaisrajoite
    psql kansalaisrajoite < kansalaisrajoite/db/create.sql
    psql kansalaisrajoite < kansalaisrajoite/db/populate.sql

    # luodaan python virtualenv ja asennetaan sinne tarvittavat kirjastot
    mkdir python-env
    virtualenv python-env
    . python-env/bin/activate
    pip install -r kansalaisrajoite/python/requirements.txt


Palvelinten konfigurointi
==========

uwsgi
----------

    # cat uwsgi/apps-enabled/kansalaisrajoite.ini 
    [uwsgi]
    socket = /run/uwsgi/app/kansalaisrajoite/socket
    virtualenv = /home/bottle/python-env
    chdir = /home/bottle/kansalaisrajoite/python
    master = true
    plugins = python
    file = main.py
    uid = bottle
    gid = www-data


nginx
----------

    # cat nginx/sites-enabled/kansalaisrajoite 
    server {
        listen 80;
        server_name kansalaisrajoite.fi;
        root /home/bottle/kansalaisrajoite/static;
    
        location / {
            try_files $uri @uwsgi;
        }
    
        location @uwsgi {
            include uwsgi_params;
            uwsgi_pass unix:/run/uwsgi/app/kansalaisrajoite/socket;
        }
    }

exim4
----------
Koska sivuston tulee pystyä lähettämään emailia, täytyy exim4 konfiguroida uudelleen.

    dpkg-reconfigure exim4-config

Olennaiset asetukset:
* Aseta tyypiksi "internet site"
* Ellei tarkoitus ole vastaanottaa emailia, aseta daemon kuuntelemaan vain localhostia
