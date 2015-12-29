#Deploying on WebFaction

##Create a WebFactionAccount
* Due to fraud alert issues and the steps required to update you service type this was a giant PITA.

##SSH
* They email you your password. Ugh.

##Create a Website
* Domains/Websites -> Websites -> Add new website
* Creating a domain worked for a new .com... weird.
* Create a new Application
  * App category : Django
  * App type: Django 1.8.7 (mod_wsgi 4.4.21/Python 2.7)
  * Open port: checked (?)
  * URL: leave alone for '/'
* Create a new 'media' Application
  * App category: Symbolic Link
  * App type: Symbolic link to static-only app
  * Extra info: (...)webapps/f2smoi/F2S-MOI/media/ (? mediaroot?)
  * URL: media

##Create A Database
* create a database user (PostgeSQL)
* Create the new DB (PostgreSQL)

##Install wagtail
* easy_install-2.7 install wagtail==1.2

##Update settings
* `cp moi/settings/production_template.py moi/settings/production.py`
  * update database settings with the user and password created above
* `vim moi/settings/__init__.py`
  * import production, not dev

##Load DB Schema
* `python manage.py migrate`
* `python manage.py createsuperuser'

##Update Apache
* `cp webapps/f2smoi/apache2/conf/httpd.conf webapps/f2smoi/apache2/conf/httpd.conf.original`
* `vim webapps/f2smoi/apache2/conf/httpd.conf`
* Change the following:
  * WSGIDaemonProcess f2smoi processes=2 threads=12 python-path=/home/f2smoi/webapps/f2smoi/F2S-MOI:/home/f2smoi/webapps/f2smoi/F2S-MOI/moi:/home/f2smoi/webapps/f2smoi/lib/python2.7
  * WSGIScriptAlias / /home/f2smoi/webapps/f2smoi/F2S-MOI/moi/moi/wsgi.py
* webapps/f2smoi/apache2/bin/restart

